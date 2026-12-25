# Various AI tools and their associated web UIs

## Notes

* These instructions are for Ubuntu 24.04
* There are a pile of scripts to run them in <https://github.com/mattcaron/ai_scripts>.

## General dependencies

This is an aggregate set of dependencies for everything in this file. Many of them have the same dependencies, so it reduces duplication.

    sudo add-apt-repository ppa:deadsnakes/ppa
    sudo apt install wget git python3.11-full python3.11-dev libgl1 libglib2.0-0 libtcmalloc-minimal4 build-essential libssl-dev libffi-dev cmake golang libclblast-dev

    sudo snap install astral-uv --classic

## Stable Diffusion Web UI (Image Generation)

### Refs

* <https://github.com/AUTOMATIC1111/stable-diffusion-webui?tab=readme-ov-file#installation-and-running>
* <https://easywithai.com/guide/how-to-install-sdxl-locally/>

### Code

1. Clone as normal with:

       git clone https://github.com/AUTOMATIC1111/stable-diffusion-webui.git
       cd stable-diffusion-webui
       git checkout dev

### Custom setup

Edit `webui-user.sh` set  `python_cmd` to:

    python_cmd="python3.11"

Because the system default python on Ubuntu 26.04 is too new.

### Setup

Run this once. It won't work, but it will get the dependencies and set
everything else up. It won't have any checkpoints, and will complain because of
that. See next step.

    cd stable-diffusion-webui
    ./webui.sh

### Download checkpoints, LoRAs, VAEs, etc

Look around <https://civitai.com>

* Put checkpoints in `stable-diffusion-webui/models/Stable-diffusion`.
* LoRAs go in `stable-diffusion-webui/models/Lora`.
* VAEs go in `stable-diffusion-webui/models/VAE`.

### Overall notes

1. As of time of writing, it seems that the best models still have below 50%
   user acceptance of their output. More workaday models have around a 20%
   acceptance rate. The shotgun approach of generating several variations and
   picking the best ones seems appropriate here.

1. Outputs are cached/stored in `stable-diffusion-webui/outputs/`. Periodic
   cleanup will be necessary lest it bloat over time.

1. VAE's seem to mess up my rendering pipeline. Not sure what that's about. Not
   using any for now (set to "None" in config and not explicitly set in any
   model checkpoint config).

1. Certain models (for example, base Flux), seem to also not like LoRA's applied
   to them, having a similar failure as described above.

#### Short list of models

**Note:** See [Stable Diffusion Notes](./stable_diffusion_notes.md) for model-specific config notes.

##### Models that work reliably

###### For people

Prompt for these was `a girl with pink hair wearing a long trenchcoat, a rainy
neon-lit futuristic city in the background`. No negative prompt. Everything else
left at defaults (even if this is not optimal use of the model).

* [AbsoluteReality](https://civitai.com/models/81458)

  ![AbsoluteReality example](./images/absolute_reality.png "AbsoluteReality example")

* [Crow & Pony | qp](https://civitai.com/models/845836/crow-and-pony-or-qp)

  ![Crow & Pony | qp example](./images/crow_pony.png)

* [CyberRealistic Pony](https://civitai.com/models/443821)

  ![CyberRealistic Pony example](./images/cyber_pony.png "CyberRealistic Pony example")

* [DreamShaper XL](https://civitai.com/models/112902)

  ![DreamShaper example](./images/dreamshaperxl.png "DreamShaper example")

* [GhostXL](https://civitai.com/models/312431/ghostxl)

  * Ghost in the Shell inspired.
  * Would likely benefit from some mechanically-related prompting (because, robots)

  ![GhostXL example](./images/ghostxl.png
 "GhostXL example")

* [Juggernaut XL](https://civitai.com/models/133005/juggernaut-xl)

  ![Juggernaut XL example](./images/juggernautxl.png
 "JuggernautXL example")

* [Lyriel](https://civitai.com/models/22922/lyriel)
  
  ![Lyriel example](./images/lyriel.png
 "Lyriel example")

* [Mega Chonk XL | qp](https://civitai.com/models/885241)

  ![Mega Chonk XL example](./images/mega_chonk.png)

* [Noteworthy | qp - ILL](https://civitai.com/models/1263181/noteworthy-or-qp)

  ![Noteworthy example](./images/noteworthy.png)

* [Pony Diffusion V6 XL](https://civitai.com/models/257749)
  * Recommends a VAE, but when I use it, the final step ends up getting all
      messed up - funny colors, etc.

  ![Pony Diffusion V6 XL example](./images/pony_diffusion_v6_xl.png "Pony Diffusion V6 XL example")

* [Pony Realism](https://civitai.com/models/372465)

  ![Pony Realism example](./images/pony_realism.png "Pony Realism example")

* [Real Dream](https://civitai.com/models/153568/real-dream)

  ![Real Dream example](./images/real_dream.png "Real Dream example")

* [Realistic Vision (Hyper)](https://civitai.com/models/4201?modelVersionId=501240)

  ![Realistic Vision example](./images/realistic_vision.png "Realistic Vision example")

* [Rev Animated](https://civitai.com/models/7371/rev-animated)

 ![Rev Animated example](./images/rev_animated.png)

* [RPG v5](https://civitai.com/models/1116)

  ![RPG v5 example](./images/rpgv5.png "RPG v5 example")

* [SD XL](https://civitai.com/models/101055/sd-xl)

  This is one of the base model upon which other models are based. However, it is still useful to have around for comparison, or to use a LoRA which was based on it and might interact strangely with some other checkpoints.

  ![SD XL example](./images/sdxl.png)

###### For monsters

Prompt for these was "a photorealistic humanoid crocodile standing upright in a swamp with jaws open".

* [NVJOB Monster Art Generator](https://civitai.com/models/72384/nvjob-monster-art-generator)

  ![NVJOB Monster Art Generator example](./images/nvjobMonsterArt.png "NVJOB
  Monster Art Generator example")

###### For retro style RPG art

This may seem oddly specific, but I have fond memories of Twilight 2000 and Battletech,
which used this art style - apparently, so do other people. Prompts were based on what
they are supposed to generate - mecha and soldiers and such.

* [RPG Rifting in the 90s](https://civitai.com/models/5324/rpg-rifting-in-the-90s)

  * Art style reminiscent of RIFTS.
  * Also good for WEG D6 Star Wars space ships.
  * Trigger is `PBOldRifRPGStyle`

  ![RPG Rifting in the
  90s example](./images/rpgRiftingInThe90s.png "RPG Rifting in the
  90s example")

* [RPG 2000's Ink and pencil style character
  generator](https://civitai.com/models/5988/rpg-2000s-ink-and-pencil-style-character-generator)

  * Art style reminiscent of Twilight 2000.
  * Also good for WEG D6 Star Wars characters.
  * Trigger is `TheRPGCharGenEsAFArt`, with a recommended weight between 0.5 and 1.12 (e.g. `(TheRPGCharGenEsAFArt:0.7)`)

  ![RPG 2000's Ink and pencil style character
  generator example](./images/rpg2000sInkAndPencil.png "RPG 2000's Ink and pencil style character
  generator example")

###### For coloring book pages

Oddly specific, I know.

* [Coloring Page Diffusion](https://civitai.com/models/22626/coloring-page-diffusion)

  ![Coloring Page Example](./images/coloring_page.png)

###### For T-Shirts and similar logos

Also oddly specific.. I know. But it's neat.

* [Magifactory T-Shirt Diffusion](https://civitai.com/models/4694/lessmagifactorygreater-t-shirt-diffusion)

  ![Magifactory T-Shirt Example](./images/magifactory_t-shirt.png)

###### LoRAs

LoRAs (Low Rank Adaptations) can be thought of as "mods" for fine tuning a base
model without generating a new model.

For more information, see [this blog entry](https://huggingface.co/blog/lora).

These are trained off a specific base model and seem to only work when paired
with that exact model. I did some "with" and "without" tests using radically different
models and the LoRAs had no effect on the output.

Example images will be given as a "with" and "without" format, using the same
prompt and seed, but adding appropriate prompt triggers and LoRA invocation tags.

* [Star Wars style LoRA](https://civitai.com/models/105329/star-wars-style-lora)
  * Base: [AbsoluteReality
    1.6](https://civitai.com/models/81458?modelVersionId=108576)
  * I compared the difference between this on AR 1.6 and 1.81 and they worked
    exactly the same way, so I'm using the latest.
  * Triggers with the keyphrase `star wars`.

  * Without:

    ![Star Wars style without LoRA
  example](./images/star_wars_without_lora.png "Star Wars style without
  LoRA example")
  
  * With:

    ![Star Wars style with LoRA example](./images/star_wars_with_lora.png "Star
  Wars style with LoRA example")
  
  * Honestly, I kind of like the "without" better - but both are fine.

**Loras for Logos**

There are several of these both for creating the channel logo and for other things - cyberpunk games, distopias, etc.

Our test phrase is `A logo for a bar with a mug full of beer, a cowboy hat, and the text "Last Chance Saloon"`.

Settings were tweaked to invoke the LoRA and to get good results based on usage notes (see the respective entries in [stable_diffusion_notes.md](./stable_diffusion_notes.md)), though geometry was left at 512 x 512 for quick tests.

Also note that most of them don't do text very well.

* [Cartoon Logo SDXL](https://civitai.com/models/234305/cartoon-logo-sdxl)

  ![Cartoon Logo Example](./images/cartoon_logo.png)

* [Harrlogos XL](https://civitai.com/models/176555/harrlogos-xl-finally-custom-text-generation-in-sd)

  ![Harrlogos Example](./images/harrlogos.png)

* [Logo Redmond](https://civitai.com/models/124609/logoredmond-logo-lora-for-sd-xl-10)

  ![Logo Redmond Example](./images/logo_redmond.png)

* [Logo Maker 9000](https://civitai.com/models/436281/logo-maker-9000-sdxl-concept)

  ![Logo Maker 9000 example](./images/logo_maker_9000.png)

##### Models that work sometimes

* [Flux.1
  [schnell]](https://huggingface.co/black-forest-labs/FLUX.1-schnell/tree/main)
  * License is Apache 2.0, so I can build off it.
  * Periodically generates noise, usually after using another model. Restarting
    the webapp seems to fix it - as long as it is the first model loaded.

    ![Flux.1
  [schnell] example](./images/flux_1_schnell.png
 "Flux.1
  [schnell] example")

* [Flux Unchained by SCG
  [SchnFu]](https://civitai.com/models/645943?modelVersionId=751510)

  * Derived from Flux.1 (above).
  * Periodically generates noise, usually after using another model. Restarting
    the webapp seems to fix it - as long as it is the first model loaded.

    ![Flux Unchained by SCG
  [SchnFu] example](./images/fluxUnchainedBySCG_schnfuV13Unet4step.png
 "Flux Unchained by SCG
  [SchnFu] example")

##### Models that don't work

* [Stable Diffusion XL
  Base](https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0/tree/main)
  * Python throws an exception when it tries to load the model.

#### Extensions

* [ReActor](https://github.com/Gourieff/sd-webui-reactor)
  * For face swaps.
  * Good for pranking your friends or just for using a face consistently
    throughout a photo set.

* [text2video](https://github.com/kabachuha/sd-webui-text2video)
  * For generating short video
  * Note that [you need to manually download and install some extra models](https://github.com/kabachuha/sd-webui-text2video?tab=readme-ov-file#where-to-get-the-weights)

* [ControlNet](https://github.com/Mikubill/sd-webui-controlnet.git)
  * Required by Deforum

* [Deforum](https://github.com/deforum-art/sd-webui-deforum)
  * For generating transformation videos (morping, etc.)
  * [Tutorial](https://stable-diffusion-art.com/deforum/)

## Ollama (for text interactions)

### References

* <https://github.com/ollama/ollama/blob/main/docs/linux.md#manual-install>

### Installation

  1. Base install:

         wget https://ollama.com/download/ollama-linux-amd64.tgz
         tar -xf ollama-linux-amd64.tgz

### Pull models with

    ollama pull <model>
    
  You can find more models at <https://ollama.com/models>

### Run it

  (Just to test - we'll use one of the scripts to run it for real).

    ollama serve

  It should start up without any errors.

### Interfaces

#### Open Web UI (for Ollama)

##### References

* <https://docs.openwebui.com/getting-started/#build-and-install-%EF%B8%8F>

##### Installation

1. Prerequisites - versions 0.5.15 and later require node22 which is, conveniently, available on Ubuntu 26.04.

    sudo apt install nodejs

1. Make a venv for it and install it

       mkdir /home/matt/storage1/ai/open-webui
       cd /home/matt/storage1/ai/open-webui
       uv venv --python 3.12
       uv pip install open-webui

1. Run it with

       uv run open-webui serve

    (or use the one script to rule them all, below)

1. To update

      cd /home/matt/storage1/ai/open-webui
      uv pip install --upgrade open-webui

1. Update open files limits

    It likes to open a ton of files which causes us to hit the 1024 open
    files limit. For AI users (right now, just me, else I'd make a
    group), let's increase that.

    Create `/etc/security/limits.d/50-matt-open-files.conf` as follows:

       matt soft nofile 65536

    (Log off and back in to have it take effect - you can check with `ulimit -n`)

#### Notes

##### RAG

1. Don't use the default embedding model (SentenceTransformers), as it is very basic. Use a proper embedding model. My current favorite is `snowflake-arctic-embed`.

1. If you change the embedding model, you need to reimport all documents. In some (many? most?) cases, this actually means removing the knowledge store, creating a new one, then re-importing things due to the database setup being set for the vector size that the embedding engine (or model?) produces.

1. If you get a file import error and a complaint that it "cannot handle this data type" and the uploaded file type is a PDF, try turning off PDF OCR. This means that it choked on some image in the document which is in some format that it doesn't understand and therefore can't process.

#### Continue plugin for VSCode / Codium

    codium --install-extension continue.continue

And then configure it:

   1. Open it by hitting Ctrl + L. That will open the sidebar and bring up the quickstart.. which is annoying and doesn't use the things we want.
   1. Click the gear to open the `config.json` at the correct spot, and set it up like this:

          "models": [
            {
              "model": "llama3.2:1b",
              "provider": "ollama",
              "title": "Llama 3.2: 1b",
              "apiBase": "http://localhost:11434/"
            },
            {
              "model": "dolphin-llama3:latest",
              "provider": "ollama",
              "title": "Dolphin Llama 3",
              "apiBase": "http://localhost:11434/"
            }
          ],
          "tabAutocompleteModel": {
            "title": "Dolphin Coder",
            "provider": "ollama",
            "model": "dolphincoder:latest",
            "apiBase": "http://localhost:11434/"
          },
          "embeddingsProvider": {
            "model": "mxbai-embed-large:latest",
            "provider": "ollama"
          },

Now you can do the AI things.

#### OpenCode

1. Install OpenCode

    1. Download latest `opencode-linux-x64.tar.gz` from <https://github.com/anomalyco/opencode/releases>, unzip it so you can run it, and put it someplace in your path.

1. Configure Ollama

    **Note:** This requires you to already have Ollama set up and to have some models you would like to use downloaded.

       ollama launch opencode --config

    Pick the models you want, then be happy.

    Once Ollama is running, for each of those models, you need to run it (with `ollama run <model>`) and then:

       /set parameter num_ctx 262144
       /save <model>-bigcontext

    Or, for models with huge possible contexts, like qwen4:

       /set parameter num_ctx 1048576
       /save <model>-hugecontext

    Note: this above is currently broken, see:
    <https://github.com/ollama/ollama/issues/17735>

    But, as a workaround:

       cat << EOF > Modelfile
       FROM <model>
       PARAMETER num_ctx 65536
       EOF

       ollama create <model>-64k

    You can check by running the `<model>-opencode` model and then checking the context size with `ollama ps`. Note that not all models support 64K contexts - some cap much lower. The above numbers are based on setting a 256K context in qwen-3.5:9b, which uses about 15GB and therefore fits in a 16GB video card.

1. Install plugin for VSCode / Codium

       codium --install-extension sst-dev.opencode

#### Page Assist for Firefox

1. Install the Page Assist extension via the normal "extensions" method.
1. Open the settings and:
    1. Under `RAG Settings`, set the model to `nomic-embed-text:latest`
1. Set the model however you want it based on what is appropriate for the hardware on which it is running.

#### ThunderAI for Thunderbird

1. Install the Thunder AI extension via the normal "Add Ons" method.
1. Open the settings and:
   1. Change "Connection Type" to `Ollama API`
   1. Set "Host Address" to `http://127.0.0.1:11434`
   1. Click `Update Ollama Models List`
   1. Select an appropriate model for the hardware on which it is running.

## AceStep 1.5

Ref: <https://github.com/ACE-Music/ACE-Step-1.5>

    git clone https://github.com/ACE-Step/ACE-Step-1.5.git
    cd ACE-Step-1.5/
    # merge in the float32 fix (see https://github.com/atlas-ocm/ACE-Step-1.5/tree/fix/cuda-dtype-env-override) so it works on my laptop (Turing GPU)
    git checkout -b mc-fixes
    git remote add fix_float32 https://github.com/atlas-ocm/ACE-Step-1.5.git
    git merge fix_float32/fix/cuda-dtype-env-override

    uv sync
    # update torch be compatible with updated (local) CUDA libs
    uv pip install --reinstall torch torchaudio torchvision --index-url https://download.pytorch.org/whl/cu134
    # which requires a newer torchao
    uv pip install torchao==0.18.0
    # add flash_attn for 20% - 30% speedup on newer hardware (Ampere+)
    uv pip install flash_attn --no-build-isolation

    # this is for me so I can find things
    ln -s .venv venv

then run with

    ./start_gradio_ui.sh

## WhisperX (for generating Subtitles / Closed Captions)

### Basic install

  The torch and torchaudio install are so it works with newer nVidia cards.

    sudo apt install nvidia-cudnn
    mkdir ~/storage1/ai/whisperx
    cd ~/storage1/ai/whisperx
    uv venv --python 3.12
    uv pip install whisperx
    uv pip install --reinstall torch torchaudio torchcodec torchmetrics torchvision --index-url https://download.pytorch.org/whl/cu134

    # this is for me so I can find things
    ln -s .venv venv

And then the `subtitle_video` script will work.

## Cleanup

When done, do:

    uv cache clean

To clean up all of uv's stuff.

## One startup script to rule them all

The scripts are in <https://github.com/mattcaron/ai_scripts> and handles optionally integrating Stable Diffusion with Open-Webui/Ollama (conditional as to whether SD is running), because we do so via a configuration fed via environment variables set by the scripts.

Alas, MusicGPT is not yet integrated with Open WebUI, so we'll have to use it separately. There's a wrapper script for it to generate several samples based on the same prompt.

There's also a wrapper script for WhisperX which sets the common things we use so we don't have to keep adding them.

Now, all that said, as nice as the Stable Diffusion integration is, it's a more simplified interface, and the one provided by Automatic111 as so many more knobs to frob - so it's accessible via the traditional web UI even when it's integrated with Open WebUI.
