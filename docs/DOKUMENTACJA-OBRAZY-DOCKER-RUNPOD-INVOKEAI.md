# Obrazy Docker dla RunPod (InvokeAI) — pełna dokumentacja architektury

> Dokument przygotowany na podstawie repo `piotrvsa-23/foto-ai-serwer`
> (stan: grudzień 2026, ostatnie commity na branchu `flux-v01`: `flux.1_v08`;
> na branchu `claude/foto-ai-runpod-setup-zzw2vi`: `CyberRXL10_v06`).
> Pisane z myślą o wykorzystaniu jako kontekst dla Claude Code w INNYM
> projekcie — stąd pełne ścieżki, pełne repo ID, dokładne komendy.

---

## 0. Najważniejsze zastrzeżenie — to są DWA OSOBNE obrazy, nie jeden

To repo buduje **dwa równoległe, niezależne obrazy Docker**, każdy na
osobnym branchu, każdy z osobnym tagiem na Docker Hub
(`piotrvsa/foto-ai-serwer`). Nie istnieje jeden obraz, który miałby
jednocześnie SDXL i FLUX jako silnik generowania obrazu — to dwa różne
podejścia budowane do porównania jakości/możliwości:

| | **Obraz "Cyber"** | **Obraz "Flux"** |
|---|---|---|
| Branch | `claude/foto-ai-runpod-setup-zzw2vi` | `flux-v01` |
| Najnowszy tag Docker Hub | `CyberRXL10_v06` (+ `latest`) | `flux.1_v08` |
| Silnik generowania obrazu | SDXL — checkpoint **CyberRealisticXL V10.0 FP16** | **FLUX.1-dev** (wariant "Unchained", bez cenzury) w formacie GGUF Q8_0 |
| Checkpoint wbudowany w obraz? | **TAK** (w `docker build`) | **NIE** — pobierany przy starcie poda |
| Model tekstowy Qwen3 (tłumaczenie promptów) | pobierany **automatycznie** przez `start.sh` | dostępny, ale instalowany **ręcznie** przez UI |

Jedyny wspólny mianownik obu obrazów to: silnik UI (**InvokeAI**), baza
Docker, sposób zarządzania Pythonem (uv) oraz ogólny wzorzec "co się da
zaszyć w obrazie, a co pobiera się przy starcie poda".

**Czego NIE ma w żadnym z tych obrazów** (ważne, bo wcześniejsze wersje
projektu to planowały): ComfyUI, SwarmUI, żadnych wtyczek ComfyUI,
Qwen-Image-Edit (model edycji obrazu — nie mylić z Qwen3, modelem
tekstowym), SUPIR. Wszystko to zostało usunięte/porzucone w pivotcie
"v15" (sierpień 2026) na rzecz czystego InvokeAI.

---

## 1. Wspólna architektura obu obrazów

### 1.1 Baza i zasada "zamrożonych wersji"

- Obraz bazowy: `nvidia/cuda:12.8.2-runtime-ubuntu22.04` (wariant
  **"runtime"**, nie "devel" — nie ma już kompilacji własnych rozszerzeń
  CUDA, bo nie ma ComfyUI; "runtime" jest mniejszy i szybszy do pobrania).
- Wszystkie wersje są **pinowane na sztywno**, nigdy `latest` dla
  zależności (InvokeAI, PyTorch, obraz bazowy CUDA) — świadoma zasada
  projektu (`koncepcja-i-zasady-budowy.md`, pkt 4.1–4.2), żeby pod na
  RunPod nigdy nie dostał po cichu nieprzetestowanej wersji przy starcie.
- **InvokeAI 6.14.0** (dokładnie ta sama wersja w obu obrazach) —
  zweryfikowana bezpośrednio w PyPI (`pypi.org/pypi/invokeai/json`, pole
  `info.version`), nie "z pamięci".

### 1.2 Instalacja InvokeAI — izolowany venv przez `uv`

```dockerfile
RUN curl -LsSf https://astral.sh/uv/install.sh | sh
ENV PATH="/root/.local/bin:${PATH}"

RUN uv venv --relocatable --prompt invoke --python 3.12 --python-preference only-managed \
        /workspace/invokeai/.venv \
    && uv pip install --python /workspace/invokeai/.venv/bin/python \
        invokeai==6.14.0 --torch-backend=cu128 \
    && rm -rf /root/.cache/uv
```

- `uv` to **oficjalny, rekomendowany przez twórców InvokeAI** instalator —
  sam zarządza dedykowanym Pythonem 3.12 (`--python-preference
  only-managed`), nie dotyka systemowego Pythona Ubuntu (który od 22.04
  jest "externally managed" wg PEP 668).
- `--torch-backend=cu128` — dopasowany dokładnie do wymagań
  `invokeai==6.14.0` (`torch<3.0,>=2.7.0`; jego własny extra `cuda` pinuje
  `torch==2.7.1+cu128` na linux/x86_64).
- Binarka silnika: `/workspace/invokeai/.venv/bin/invokeai-web`.
- Zestaw pakietów systemowych jest celowo minimalny: `ca-certificates`,
  `curl`, `libgl1`, `libglib2.0-0` (ostatnie dwa — wymagane przez opencv,
  zależność InvokeAI; bez nich `ImportError: libGL.so.1`). Brak
  `git`/`git-lfs`/`ffmpeg`/Pythona 3.11 z PPA deadsnakes — to były
  pozostałości po ComfyUI.

### 1.3 `invokeai.yaml` — dlaczego `scan_models_on_startup: true` jest krytyczne

Oba obrazy zaszywają w sobie ten plik (`/workspace/invokeai/root/invokeai.yaml`):

```yaml
schema_version: "4.0.3"
scan_models_on_startup: true
```

Powód: **Container Disk na RunPod jest efemeryczny** — baza danych
InvokeAI (`databases/invokeai.db`, gdzie żyje rejestr "jakie modele są
zainstalowane") powstaje od zera przy **każdym** starcie kontenera. Samo
położenie pliku modelu na dysku (np. zaszytego w obrazie checkpointu) NIE
wystarcza, żeby InvokeAI go "zobaczył" w UI — rejestracja w bazie to
osobny krok. `scan_models_on_startup: true` każe InvokeAI przy starcie
przeskanować cały folder modeli i samodzielnie zarejestrować każdy
nieznaleziony jeszcze w bazie plik. Bez tej flagi zaszyty checkpoint
leżałby na dysku, ale nigdy nie pojawiłby się w Model Managerze.

### 1.4 Dlaczego dodatkowe modele NIE są (w większości) zaszywane w obrazie

Historyczna decyzja, ważna żeby nie powtórzyć błędu: pierwsze próby
zaszycia wszystkich modeli w obrazie przez GitHub Actions CI kończyły się
porażką z dwóch powodów:
1. Darmowe runnery GitHub Actions mają tylko ok. **16-17GB** wolnego
   dysku — nie starcza na checkpoint + wszystkie dodatki naraz
   ("no space left on device").
2. Buildy wieszały się bez logów na ~25-30 min przy próbie `cache-from`/
   `cache-to: type=gha` w workflow.

RunPod ma dużo więcej dysku i stabilniejsze łącze, więc **ten sam kod
pobierający** (ten sam `huggingface_hub`/`curl`), który padał w CI,
działa bez problemu przeniesiony do momentu **startu poda** zamiast
`docker build`. Stąd wzorzec w obu obrazach: **jeden kluczowy checkpoint
(czasem) zaszyty w obrazie, wszystko inne pobierane przez `start.sh` przy
każdym starcie kontenera** (pobieranie jest idempotentne — pomija pliki,
które już są na dysku).

### 1.5 Naprawa DNS w `start.sh` (dotyczy obu obrazów)

Baza Ubuntu 22.04 ma `/etc/resolv.conf` wskazujący na stub
`systemd-resolved` (127.0.0.53), który **nie działa wewnątrz kontenera
Docker** (brak systemd/init) — każde zapytanie DNS (np. do
`huggingface.co`) kończy się błędem "Temporary failure in name
resolution", potwierdzone na realnych podach RunPod. `start.sh` na
samym początku nadpisuje ten plik publicznym DNS (8.8.8.8, 1.1.1.1) —
musi się to dziać przy **każdym starcie**, bo to nie jest trwała zmiana
obrazu, tylko stanu kontenera.

### 1.6 Tokeny HuggingFace / Civitai — bezpieczeństwo i odporność na błędy

- `HUGGINGFACE_TOKEN` i `CIVITAI_API_KEY` **nigdy nie są zaszyte w obrazie
  ani w repo** — użytkownik wpisuje je sam w RunPod, w sekcji "Environment
  Variables" (jako zaszyfrowany "Secret"). `start.sh` tylko je **czyta** z
  env i wstrzykuje do configu InvokeAI (Civitai → `invokeai.yaml`,
  `remote_api_tokens`; HF → `huggingface_hub.login()`).
- Oba bloki obsługi tokenów są celowo owinięte w jawne `if ... then ...
  else ... fi`, **nie** uproszczone do gołych wywołań Pythona — skrypt
  działa pod `set -euo pipefail`. Realny incydent produkcyjny: zły/
  odrzucony token zabijał cały skrypt startowy w tym miejscu, przez co
  RunPod zapętlał restart kontenera co ~15-20s w nieskończoność, a
  InvokeAI nigdy się nie uruchamiał. Naprawa gwarantuje, że zły token
  tylko wypisuje ostrzeżenie i kontynuuje bez niego — **nigdy** nie może
  zablokować startu poda.

### 1.7 Port i tryb uruchomienia

Oba obrazy nasłuchują wyłącznie na porcie **9090** (jedyny port od
pivotu "v15" — wcześniej był też port ComfyUI). Zmienne środowiskowe:
`INVOKEAI_HOST=0.0.0.0`, `INVOKEAI_PORT=9090`.

---

## 2. Obraz "Cyber" (branch `claude/foto-ai-runpod-setup-zzw2vi`)

### 2.1 Checkpoint wbudowany w obraz

`CyberRealisticXLPlay_V10.0_FP16.safetensors` (SDXL, ~6.6GB) jest
**pobierany w czasie `docker build`** przez `curl`, z weryfikacją SHA256,
i trafia na stałe do `/workspace/invokeai/root/models/sdxl/main/`.

Dlaczego zaszyty, a nie pobierany przy starcie (inaczej niż reszta): przy
próbach pobierania przez UI InvokeAI (przy starcie poda) ten plik
regularnie wisiał bez pobrania ani jednego bajta — jest składowany przez
HuggingFace w systemie **"Xet"**, który ma w tym projekcie udokumentowaną
historię problemów z wewnętrznymi downloaderami. Zaszycie go **raz, w
CI**, przez zwykły `curl` omija ten problem całkowicie.

Dokładne flagi `curl` użyte do pobrania (wypracowane po realnej awarii
builda):

```bash
curl --http1.1 --fail --retry 5 --retry-all-errors --retry-delay 5 \
     -C - --connect-timeout 15 --max-time 1800 ...
```

- `--retry-all-errors` — konieczne, bo domyślny `--retry` nie obejmuje
  resetów strumienia HTTP/2 (np. curl exit code 92).
- `-C -` — wznawia pobieranie częściowe zamiast zaczynać 6.6GB od zera.
- `--http1.1` — unika resetów strumieni HTTP/2 w ogóle, dla tego
  pojedynczego, sekwencyjnego pobrania.

### 2.2 Modele dodatkowe — pobierane automatycznie przez `start.sh` przy KAŻDYM starcie poda

| Co | Źródło (repo/URL) | Ścieżka docelowa |
|---|---|---|
| VAE | `madebyollin/sdxl-vae-fp16-fix` (snapshot_download) | `/workspace/invokeai/root/models/sdxl/vae/sdxl-vae-fp16-fix` |
| IP-Adapter image encoder | `InvokeAI/ip_adapter_sdxl_image_encoder` | `/workspace/invokeai/root/models/any/clip_vision/ip_adapter_sdxl_image_encoder` |
| ControlNet SDXL — canny | `xinsir/controlnet-canny-sdxl-1.0` | `/workspace/invokeai/root/models/sdxl/controlnet/<nazwa>` |
| ControlNet SDXL — depth | `diffusers/controlnet-depth-sdxl-1.0` | j.w. |
| ControlNet SDXL — openpose | `xinsir/controlnet-openpose-sdxl-1.0` | j.w. |
| ControlNet SDXL — tile | `xinsir/controlnet-tile-sdxl-1.0` | j.w. |
| **Tekstowy LLM Qwen3** (tłumaczenie promptów, NIE generowanie obrazu) | `huihui-ai/Huihui-Qwen3-4B-Instruct-2507-abliterated` | `/workspace/invokeai/root/models/any/text_llm/qwen3-4b-abliterated` |
| IP-Adapter Standard | `ip-adapter_sdxl_vit-h.safetensors` (curl) | `/workspace/invokeai/root/models/sdxl/ip_adapter/` |
| IP-Adapter Plus | `ip-adapter-plus_sdxl_vit-h.safetensors` (curl) | j.w. |
| Upscaler SwinIR | GitHub release (curl) | `/workspace/invokeai/root/models/any/upscale/` |
| LoRA "Add Detail - Slider" | Civitai (curl, wymaga `CIVITAI_API_KEY`) | `/workspace/invokeai/root/models/sdxl/lora/add-detail-slider_sdxl.safetensors` |

Świadomie pominięte ControlNety: scribble, soft-edge (redundantne wobec
canny/tile dla tego zastosowania). LoRA **celowo nie jest zaszywana w
obrazie** — mały plik, użytkownik aktywnie eksperymentuje z różnymi
zestawami, zaszycie wymagałoby pełnego rebuildu przy każdej zmianie.

### 2.3 Model tekstowy Qwen3 — do czego dokładnie służy

**To NIE jest model generujący/edytujący obrazy.** To mały model
tekstowy (LLM), który zasila wbudowaną w InvokeAI 6.14.0 funkcję
**"Expand Prompt"** (ikona ✨ przy polu Positive Prompt):

- Tłumaczy opis wpisany **po polsku** na angielski.
- Jednocześnie formatuje go w stylu tagów/wag odpowiednim dla SDXL
  (krótkie frazy oddzielone przecinkami, zamiast pełnych zdań).
- Wymaga ręcznie skonfigurowanego **"System Prompt"** w UI InvokeAI —
  domyślny system prompt InvokeAI NIE tłumaczy, tylko rozwija tekst w
  tym samym języku.
- Wariant **"-abliterated"** (usunięta odmowa odpowiedzi) wybrany
  celowo — zwykły Qwen3-Instruct czasem odmawia rozwijania opisów
  NSFW-adjacent, co psułoby to narzędzie dokładnie tam, gdzie jest
  najbardziej potrzebne (checkpointy w tym projekcie są NSFW-capable).

**Historia błędu (ważne, żeby się nie powtórzyło):** pierwotnie wybrany
model `huihui-ai/Qwen3-4B-abliterated` okazał się repo **gated** na
HuggingFace (błąd 401/403 "not in authorized list") — potwierdzone
dwoma niezależnymi testami na RunPod (z tokenem HF i bez). Zweryfikowano
bezpośrednim żądaniem HEAD, że `huihui-ai/Huihui-Qwen3-4B-Instruct-2507-abliterated`
(ten sam autor/rodzina, wariant Instruct-2507) zwraca HTTP 200
(publiczny) — na niego podmieniono `repo_id` w `start.sh`.

Dokładne treści System Promptów (do wklejenia w UI InvokeAI,
Model Manager → Expand Prompt → Manage system prompts):

**Dla CyberRealisticXL (tagi SDXL):**
```
Jesteś ekspertem od promptów SDXL dla Stable Diffusion. Użytkownik poda opis po polsku. Przetłumacz go i zamień na prompt w stylu tagów/fraz po angielsku, rozdzielonych przecinkami, z wagami we WŁAŚCIWEJ dla InvokeAI składni: (fraza)1.2 — NIGDY (fraza:1.2) z dwukropkiem. Używaj wag tylko tam, gdzie naprawdę podkreślają ważny element. Wypisz tylko finalny prompt, nic więcej.
```

> **Uwaga o składni wag:** InvokeAI używa `(fraza)1.2` (waga po
> nawiasie, bez dwukropka) — to NIE jest to samo co Automatic1111/
> ComfyUI/Civitai, które używają `(fraza:1.2)`. Prompty skopiowane wprost
> z Civitai mogą nie zadziałać poprawnie w InvokeAI bez tej korekty.

### 2.4 Pełna sekwencja startowa `start.sh` (obraz Cyber)

Logowana z numeracją `[1/4]`–`[4/4]` i czasem od startu skryptu:

1. **[1/4]** Tworzy strukturę folderów pod `/workspace`
   (input/output/cache/invokeai/root).
2. **[2/4]** Konfiguruje tokeny HF/Civitai, jeśli są ustawione (patrz
   1.6) — bezpiecznie, nigdy nie blokuje startu.
3. **[3/4]** Pobiera modele dodatkowe (tabela w 2.2) — **w pierwszym
   planie (foreground), przed** startem InvokeAI. To celowe: `
   scan_models_on_startup: true` skanuje **tylko raz**, przy starcie
   InvokeAI — pobieranie w tle, ścigające się ze startem InvokeAI,
   zostawiłoby część modeli niezarejestrowaną do następnego restartu.
4. **[4/4]** `exec /workspace/invokeai/.venv/bin/invokeai-web --root
   /workspace/invokeai/root` — przejmuje proces główny kontenera.

Nic w `start.sh` nigdy nie aktualizuje samego InvokeAI — silnik zostaje
zamrożony w wersji zaszytej w obrazie; skrypt tylko tworzy foldery,
wstrzykuje tokeny i pobiera pliki modeli.

---

## 3. Obraz "Flux" (branch `flux-v01`)

### 3.1 Zasadnicza różnica wobec obrazu Cyber: ŻADEN checkpoint nie jest zaszyty w obrazie

W przeciwieństwie do obrazu Cyber, obraz Flux to "goły" InvokeAI —
**wszystkie** modele (główny checkpoint, VAE, T5/CLIP encodery,
IP-Adapter, ControlNet, upscaler) pobiera `start.sh` przy starcie poda.

### 3.2 Checkpoint — "Flux Unchained" GGUF Q8_0

- Repo: `GraydientPlatformAPI/flux-unchained`, plik
  `fluxunchained-dev-q8-0-v2.gguf` (~12.7GB).
- Pobierany przez `huggingface_hub.hf_hub_download` (mechanizm `hf_xet` —
  równoległe, wieloczęściowe pobieranie), **nie** przez wewnętrzny
  downloader InvokeAI (REST API) — ten ostatni wisiał bez pobrania
  jednego bajtu dla plików składowanych przez HF w systemie "Xet"
  (dokładnie ten sam problem co z checkpointem Cyber, patrz 2.1).
- Trafia do: `/workspace/invokeai/root/models/flux/main/fluxunchained-dev-q8-0-v2.gguf`.
- "Unchained" = wariant FLUX.1-dev bez wbudowanych ograniczeń treści
  (odpowiednik "uncensored").
- Format GGUF wybrany celowo — InvokeAI 6.14.0 natywnie go wspiera
  (`Main_GGUF_FLUX_Config` / `FluxGGUFCheckpointModel`), potwierdzone
  wprost w kodzie źródłowym InvokeAI (komentarz przy obejściu błędu
  kształtu `img_in.weight` odnosi się dokładnie do tej rodziny modeli
  "flux-unchained").
- Q8_0 (nie Q6_K) — pod RTX 4090 (24GB VRAM): najwyższa jakość
  kwantyzacji, która nadal mieści się w VRAM razem z T5/CLIP/VAE
  (~18GB łącznie).

**Historia błędu — ważna, bo tłumaczy, dlaczego checkpoint nie jest w
formacie HuggingFace Diffusers:** pierwsza wersja gałęzi próbowała
zaszyć `shauray/flux.1-dev-uncensored-q4`. Po realnym teście InvokeAI
oznaczył go jako "Unknown" — niemożliwy do wybrania. Przyczyna
potwierdzona inspekcją nagłówka pliku `.safetensors` bezpośrednio z
HuggingFace (bez pobierania całego pliku): to nie jest surowy
checkpoint w konwencji BFL/InvokeAI (klucze `double_blocks.`), tylko
format HuggingFace Diffusers (`transformer_blocks.`, `x_embedder.`,
`config.json` z `_class_name: FluxTransformer2DModel`) — mimo że
faktycznie skwantyzowany (bitsandbytes-NF4), InvokeAI szuka konkretnie
konwencji BFL i jej tam nie znajduje.

### 3.3 Pozostałe modele Flux — pobierane przez `start.sh`

| Co | Mechanizm | Źródło | Ścieżka docelowa |
|---|---|---|---|
| VAE | `curl` | `ffxvs/vae-flux` → `ae.safetensors` | `/workspace/invokeai/root/models/flux/vae/ae.safetensors` |
| IP-Adapter | `curl` | `XLabs-AI/flux-ip-adapter-v2` → `ip_adapter.safetensors` | `/workspace/invokeai/root/models/flux/ip_adapter/ip_adapter.safetensors` |
| Upscaler SwinIR | `curl` | GitHub release | `/workspace/invokeai/root/models/any/upscale/` |
| CLIP ViT-L image encoder | `snapshot_download` | `InvokeAI/clip-vit-large-patch14` | `/workspace/invokeai/root/models/any/clip_vision/clip-vit-large-patch14` |
| ControlNet Union | `snapshot_download` | `InstantX/FLUX.1-dev-Controlnet-Union` | `/workspace/invokeai/root/models/flux/controlnet/FLUX.1-dev-Controlnet-Union` |
| **T5-XXL int8** (text encoder) | patrz 3.4 | `InvokeAI/t5-v1_1-xxl::bnb_llm_int8` | instalowany przez REST API InvokeAI |
| **CLIP-L text encoder** | patrz 3.4 | `InvokeAI/clip-vit-large-patch14-text-encoder::bfloat16` | instalowany przez REST API InvokeAI |

### 3.4 T5-XXL i CLIP-L — dlaczego instalowane przez REST API InvokeAI, nie ręcznym kopiowaniem plików

To najbardziej "wymęczony" fragment tego obrazu, warty osobnego
wyjaśnienia, bo dotyka ogólnej lekcji dla tego typu modeli:

1. Pierwsza próba: ręczne `snapshot_download` + spłaszczenie folderu, tak
   jak dla VAE/CLIP-vision/ControlNet. **Nie zadziałało** — podfolder
   `bfloat16` (CLIP-L) i `bnb_llm_int8` (T5) mają jeszcze jeden poziom
   zagnieżdżenia niż oczekiwany (`bfloat16/text_encoder/...`), więc
   ręczne spłaszczenie zostawiało pliki o jeden poziom za głęboko —
   skaner InvokeAI rejestrował zły korzeń modelu, co kończyło się
   błędem `OSError: Repo id must be in the form...` przy próbie użycia.
2. Naprawa: zamiast zgadywać układ folderów, `start.sh` uruchamia
   InvokeAI **w tle**, czeka aż wystartuje jego REST API, i zleca mu
   przez `POST /api/v2/models/install` instalację **dokładnie tym samym
   mechanizmem**, którego używa własny Model Manager InvokeAI (Add Model
   → HuggingFace Repo ID). To jedyny sprawdzony sposób poprawnej
   instalacji źródeł typu `repo::subfolder` w tym projekcie.
3. **Przyspieszenie (eksperyment, potwierdzony):** sam REST API
   InvokeAI pobiera bez `hf_xet` (wolno — T5 trwał ~15 minut). Naprawa:
   `start.sh` NAJPIERW pobiera pliki T5/CLIP-L szybko przez
   `snapshot_download` (z `hf_xet`) do lokalnego stagingu **całkowicie
   poza** folderem modeli InvokeAI (`/workspace/t5_staging/...` — nie
   `models/...`!), po czym [4/4] zleca REST API instalację **z tej
   lokalnej ścieżki** zamiast z `repo_id::subfolder`. InvokeAI wtedy
   tylko weryfikuje/rejestruje już gotowe pliki, bez ponownego wolnego
   pobierania. Wynik: T5 pobrany w 56 sekund zamiast ~15 minut.
4. **Dlaczego staging musi leżeć POZA `models/`:** wcześniejsza wersja
   tej optymalizacji stawiała staging wewnątrz drzewa modeli
   (`models/any/t5_encoder/...`) — `scan_models_on_startup` (który
   skanuje **cały** folder modeli przy każdym starcie) znajdował te
   pliki ZANIM krok instalacji REST API zdążył je poprawnie
   zarejestrować, i rejestrował je sam, z tym samym błędem zagnieżdżenia
   co w punkcie 1 — efekt: śmieciowy wpis "text_encoder_2 (Unknown)" w
   Model Managerze obok poprawnie zainstalowanego T5.
5. **Limit oczekiwania na start REST API podniesiony do 15 minut** —
   wewnętrzny skan modeli InvokeAI przy starcie (hashowanie checkpointu
   GGUF i reszty plików) może, w zależności od szybkości dysku
   konkretnego węzła RunPod, trwać ponad 3.5 minuty; zbyt krótki limit
   (pierwotnie 3 min) powodował, że skrypt poddawał się za wcześnie i
   **całkowicie pomijał** zlecenie instalacji T5+CLIP-L (przycisk
   "Invoke" zostawał trwale zablokowany, bo FLUX wymaga obu jako
   twardej zależności).

### 3.5 Model tekstowy Qwen3 w obrazie Flux — RÓŻNICA wobec obrazu Cyber

To jest kluczowa różnica proceduralna między oboma obrazami:

- **W obrazie Flux model LLM Qwen3 NIE jest pobierany automatycznie.**
  Trzeba go doinstalować **ręcznie, raz na pod**, przez Model Manager →
  "+ Add Models" → zakładka HuggingFace → wklejenie repo ID
  `huihui-ai/Huihui-Qwen3-4B-Instruct-2507-abliterated` → "Install
  Repo". Zostaje na dysku poda, dopóki się go nie usunie albo nie
  stworzy nowego poda.
- Po instalacji trzeba ustawić osobny System Prompt (bo FLUX woli pełne,
  opisowe zdania po angielsku, nie tagi jak SDXL):

```
Jesteś ekspertem od promptów do generowania obrazów AI. Użytkownik poda krótki opis po polsku. Przetłumacz go i rozwiń w szczegółowy, żywy opis PO ANGIELSKU, odpowiedni do generowania obrazu. Wypisz tylko finalny angielski prompt, nic więcej.
```

### 3.6 Pełna sekwencja startowa `start.sh` (obraz Flux)

1. Tworzy strukturę folderów.
2. Konfiguruje tokeny HF/Civitai, jeśli ustawione (opcjonalne w tym
   wariancie — żadne ze źródeł nie jest gated, ale zostawione dla
   spójności z obrazem Cyber i na wypadek dodania gated modelu ręcznie
   później).
3. Pobiera checkpoint + VAE/IP-Adapter/SwinIR (curl/hf_hub_download) oraz
   CLIP-vision/ControlNet Union (snapshot_download) — foreground.
4. Uruchamia InvokeAI **w tle**, zleca mu przez REST API instalację
   T5-XXL int8 + CLIP-L (z lokalnego stagingu, patrz 3.4), czeka na ich
   ukończenie (limit 15 min), po czym oddaje kontrolę procesowi InvokeAI
   (pierwszy plan, port 9090).

---

## 4. CI/CD — jak zbudować i wypchnąć nowy obraz na Docker Hub

Dwa osobne workflow w `.github/workflows/`:

### 4.1 `docker-build-test.yml` — tylko test builda

- Uruchamia się **automatycznie** po każdym pushu zmian do `Dockerfile`
  lub `scripts/**`.
- Buduje obraz TYLKO żeby sprawdzić, czy się buduje bez błędów.
- **Nic nie wysyła na Docker Hub.**
- Sprawdzenie wyniku: `https://github.com/piotrvsa-23/foto-ai-serwer/actions`
  → szukać zielonego ptaszka przy "Test builda obrazu Docker" na
  właściwym branchu (`claude/foto-ai-runpod-setup-zzw2vi` = Cyber,
  `flux-v01` = Flux).

### 4.2 `docker-push.yml` — faktyczny build + push na Docker Hub

- Uruchamia się **wyłącznie ręcznie** (`workflow_dispatch`) — świadome
  zabezpieczenie, żeby nic nie trafiało na Docker Hub bez wyraźnego
  kliknięcia.
- Procedura ręczna (przez przeglądarkę, bez terminala):
  1. `github.com/piotrvsa-23/foto-ai-serwer/actions` → lewy panel →
     "Wypchnij obraz na Docker Hub" → przycisk "Run workflow".
  2. W polu "Use workflow from" wybrać **właściwy branch** (krytyczne —
     domyślny `main` wypchnąłby nieaktualny/inny kod).
  3. W polu tekstowym wpisać dokładny tag obrazu (np. `CyberRXL10_v06`
     albo `flux.1_v08`) — tag `latest` jest dodawany zawsze automatycznie
     obok niego.
  4. "Run workflow" — build + push trwa 10-20 minut (buduje cały obraz
     od zera, potem wysyła na Docker Hub).
- Weryfikacja: `https://hub.docker.com/r/piotrvsa/foto-ai-serwer/tags` —
  szukać tagu z aktualną datą "Last pushed" (repo publiczne, nie trzeba
  się logować).
- Repo jest **publiczne**, więc GitHub Actions jest całkowicie darmowy i
  bez limitu minut.

---

## 5. Jak uruchomić gotowy obraz na RunPod

Ustawienia specyficzne dla tych obrazów przy tworzeniu poda:

| Pole | Wartość |
|---|---|
| GPU | RTX 4090 (24GB VRAM) |
| Container Image | `piotrvsa/foto-ai-serwer:<tag>` (np. `:latest`, `:CyberRXL10_v06`, `:flux.1_v08`) — pole typu "Custom Container" |
| Container Disk | 200 GB |
| Volume Disk / Network Volume | **wyłączone** — świadomie nieużywane, wszystko efemeryczne poza samym obrazem |
| Expose HTTP Ports | `9090` |
| Environment Variables (opcjonalne, jako zaszyfrowany Secret 🔑) | `HUGGINGFACE_TOKEN`, `CIVITAI_API_KEY` |

Po "Deploy": RunPod najpierw pobiera obraz (status "Pulling image" —
może potrwać kilka-kilkanaście minut dla obrazu Cyber z wbudowanym
checkpointem, jednorazowy koszt), potem `start.sh` leci automatycznie.
Logi (zakładka "Logs" na stronie poda) pokazują własne znaczniki
`>>> [HH:MM:SS] (+Xs od startu skryptu)` z numeracją kroków, a po
ostatnim kroku przechodzą w komunikaty InvokeAI — szukać linii
potwierdzającej nasłuch na porcie 9090.

Dostęp do UI: `https://<ID-poda>-9090.proxy.runpod.net` w zwykłej
przeglądarce.

**Krytyczne przed zamknięciem poda:** Container Disk kasowany jest
bezpowrotnie przy Terminate; Stop teoretycznie zachowuje dysk, ale w
praktyce RunPod czasem nie potrafi wznowić zatrzymanego poda na tej
samej karcie GPU. Zawsze pobrać `/workspace/output/` na swój komputer
**przed** Stop/Terminate — modele doinstalowane ręcznie (np. Qwen3 w
obrazie Flux) też nie przetrwają utraty Container Disku.

Koszt orientacyjny: 0,39-0,70 €/h (RTX 4090, Community vs Secure Cloud)
+ drobny koszt proporcjonalny Container Disk.

---

## 6. Mapa ścieżek na dysku (skrót, oba obrazy)

```
/workspace/
├── invokeai/
│   ├── .venv/                              ← izolowany venv (uv, Python 3.12)
│   │   └── bin/invokeai-web                ← binarka silnika
│   └── root/
│       ├── invokeai.yaml                   ← zaszyty w obrazie (scan_models_on_startup: true)
│       ├── databases/invokeai.db           ← tworzona OD ZERA przy każdym starcie
│       └── models/
│           ├── sdxl/main/                  ← [Cyber] checkpoint CyberRealisticXL (zaszyty w obrazie)
│           ├── sdxl/vae/, sdxl/controlnet/, sdxl/ip_adapter/, sdxl/lora/   ← [Cyber] dodatki z start.sh
│           ├── flux/main/                  ← [Flux] checkpoint GGUF (pobierany przy starcie)
│           ├── flux/vae/, flux/ip_adapter/, flux/controlnet/              ← [Flux] dodatki z start.sh
│           └── any/
│               ├── text_llm/qwen3-4b-abliterated/  ← [Cyber: auto / Flux: ręcznie] LLM tłumaczenia promptów
│               ├── clip_vision/
│               └── upscale/
├── t5_staging/                             ← [Flux] staging T5/CLIP-L POZA drzewem models/ (celowo)
├── input/
├── output/                                  ← pobrać PRZED Stop/Terminate poda!
└── scripts/start.sh                         ← jedyny auto-uruchamiany entrypoint (CMD)
```

---

## 7. Lekcje/pułapki warte zapamiętania przy pracy z tym typem obrazu

1. **Pliki składowane przez HuggingFace w systemie "Xet"** regularnie
   wieszają się bez pobrania bajtu, gdy pobierane przez wewnętrzne
   downloadery (UI InvokeAI, jego REST API z surowym URL-em). Zwykły
   `curl` na endpoint `resolve/main/` działa niezawodnie dla pojedynczych
   plików; dla plików z podfolderami lepiej `huggingface_hub.hf_hub_download`
   / `snapshot_download` (klient `hf_xet` — równoległe pobieranie).
2. **`curl -L` usuwa nagłówek `Authorization` przy przekierowaniu na inny
   host** (od curl 7.58.0, naprawa CVE-2018-1000007) — token HF nigdy nie
   dotrze do faktycznego CDN, jeśli nie doda się `--location-trusted`
   (bezpieczne tylko gdy cel przekierowania to zawsze własna
   infrastruktura CDN tego samego dostawcy).
3. **`scan_models_on_startup` skanuje CAŁE drzewo `models/`** — jakikolwiek
   plik tymczasowy/staging położony wewnątrz tego drzewa przed
   właściwą, jawną instalacją modelu ryzykuje błędną auto-rejestrację
   (zły poziom zagnieżdżenia folderu → wpis "Unknown" w Model Managerze).
   Staging dla plików wieloetapowej instalacji musi leżeć **poza**
   folderem modeli.
4. **Repo HuggingFace z podfolderami o niestandardowej głębokości**
   (`bfloat16/text_encoder/...`, `bnb_llm_int8/text_encoder_2/...`) nie
   da się bezpiecznie "spłaszczyć" ręcznie przez zgadywanie struktury —
   jedyny niezawodny sposób w tym projekcie to zlecenie instalacji przez
   **własne REST API InvokeAI** (ten sam mechanizm co ręczne dodanie
   modelu w UI), ewentualnie z lokalnego stagingu dla przyspieszenia.
5. **Błędny/odrzucony token nie może nigdy przerwać `start.sh`** pod
   `set -euo pipefail` — obsługa tokenów musi być jawnie owinięta w
   `if/else`, inaczej RunPod zapętla restart kontenera bez końca.
6. **DNS trzeba naprawiać przy każdym starcie kontenera**, nie tylko raz
   w obrazie — to stan środowiska uruchomieniowego, nie obrazu.
7. **Format pliku checkpointu musi odpowiadać konkretnej konwencji nazw
   kluczy, jakiej szuka silnik** (BFL dla FLUX w InvokeAI, nie HuggingFace
   Diffusers) — sam fakt, że plik jest poprawnym, skwantyzowanym
   checkpointem, nie gwarantuje rozpoznania przez silnik.
8. **Duże pliki nie mieszczą się w budżecie dysku darmowych runnerów
   GitHub Actions** (~16-17GB) — pobieranie dużych dodatkowych modeli
   lepiej przenieść z czasu builda (CI) na czas startu poda (RunPod, gdzie
   dysku i łącza jest znacznie więcej).
