# Claude Code Local Setup

Documents attempt to set up Claude Code against a locally deployed QWen model
running throught Ollama on iMac.

# Install the Ollama Engine and qwen model

```
ly232@iMacPro claude-code-local-setup % brew install ollama

==> Auto-updating Homebrew...
Adjust how often this is run with `$HOMEBREW_AUTO_UPDATE_SECS` or disable with
`$HOMEBREW_NO_AUTO_UPDATE=1`. Hide these hints with `$HOMEBREW_NO_ENV_HINTS=1` (see `man brew`).
==> Auto-updated Homebrew!
Updated 2 taps (homebrew/core and homebrew/cask).
==> New Formulae
apache-arrow-adbc-glib: GLib bindings for Apache Arrow ADBC
apfel: Apple Intelligence from the command-line, with OpenAi-compatible API server
cc-connect: Bridges local AI coding agents to messaging platforms
dart-sass: Reference implementation of Sass, written in Dart
erfa: Essential Routines for Fundamental Astronomy
floresta: Lightweight and embeddable Bitcoin client, built for sovereignty
forgecode: AI-enhanced terminal development environment
fvm: Manage Flutter SDK versions per project
hf-mount: Mount Hugging Face Buckets and repos as local filesystems
lazymake: Modern TUI for Makefiles
libheif-plugins: ISO/IEC 23008-12:2017 HEIF file format decoder and encoder
mcp-remote: Remote proxy for Model Context Protocol with OAuth support
nbytes: Library of byte handling functions extracted from Node.js core
odinfmt: Formatter for The Odin Programming Language
ols: Language server for The Odin Programming Language
openssl@4: Cryptography and SSL/TLS Toolkit
overturemaps: Python tools for interacting with Overture Maps data
paneru: Sliding, tiling window manager for MacOS
pocket-id: Open-source identity provider for secure user authentication
rabbitmqadmin: Command-line tool for RabbitMQ that uses the HTTP API
resticprofile: Configuration profiles manager and scheduler for restic backup
rpiboot: Raspberry Pi USB boot tool for Compute Modules
rustpython: Python Interpreter written in Rust
sarif-fmt: Pretty print SARIF files to easy human readable output
sdl3_mixer: Sample multi-channel audio mixer library
sheets: Terminal based spreadsheet tool
skip: Tool for building Swift apps for Android
try: Quickly manage and navigate project directories for experiments
vite-plus: Unified toolchain and entry point for web development
zig@0.15: Programming language designed for robustness, optimality, and clarity

You have 20 outdated formulae installed.

==> Fetching downloads for: ollama
✔︎ Bottle Manifest ollama (0.21.2_1)                                                                  Downloaded   13.9KB/ 13.9KB
✔︎ Bottle ollama (0.21.2_1)                                                                           Downloaded   14.6MB/ 14.6MB
==> Pouring ollama--0.21.2_1.sonoma.bottle.tar.gz
==> Caveats
To start ollama now and restart at login:
  brew services start ollama
Or, if you don't want/need a background service you can just run:
  OLLAMA_FLASH_ATTENTION="1" OLLAMA_KV_CACHE_TYPE="q8_0" /usr/local/opt/ollama/bin/ollama serve
==> Summary
🍺  /usr/local/Cellar/ollama/0.21.2_1: 9 files, 39.5MB
==> Running `brew cleanup ollama`...
Disable this behaviour by setting `HOMEBREW_NO_INSTALL_CLEANUP=1`.
Hide these hints with `HOMEBREW_NO_ENV_HINTS=1` (see `man brew`).
```

Set up larger context:

```
FROM qwen2.5-coder:7b
# Set context to 32k to match the model's training
PARAMETER num_ctx 32768
# Optimize for your 32GB RAM
PARAMETER num_thread 8
```

Then start the server:

```
ollama serve
```

Pull Qwen model:

```
ollama pull qwen2.5-coder:7b

pulling manifest 
pulling 60e05f210007: 100% ▕█████████████████████████████████████████████████▏ 4.7 GB                         
pulling 66b9ea09bd5b: 100% ▕█████████████████████████████████████████████████▏   68 B                         
pulling 1e65450c3067: 100% ▕█████████████████████████████████████████████████▏ 1.6 KB                         
pulling 832dd9e00a68: 100% ▕█████████████████████████████████████████████████▏  11 KB                         
pulling d9bb33f27869: 100% ▕█████████████████████████████████████████████████▏  487 B                         
verifying sha256 digest 
writing manifest 
success 
ly232@iMacPro claude-code-local-setup % 
```

Also try pulling smaller model:

```
ollama pull qwen2.5-coder:3b
```

Register model (notably, settup up proper context window):

```
ollama create qwen-7b -f qwen2.5-coder:7b.mf
ollama create qwen-3b -f qwen2.5-coder:3b.mf
```

# Test Ollama before Claude Code

```
time curl http://localhost:11434/api/generate -d '{
  "model": "qwen2.5-coder:3b",
  "prompt": "Why is the sky blue?",
  "stream": false
}'

{"model":"qwen2.5-coder:3b","created_at":"2026-04-27T04:53:34.974271Z","response":"The sky appears blue due to an optical phenomenon known as Rayleigh scattering. When sunlight passes through Earth's atmosphere, it encounters various molecules and dust particles that scatter the light in all directions.\n\nHere's how it works:\n\n1. **Composition of Light**: Sunlight consists of a range of colors, including red, orange, yellow, green, blue, indigo, and violet (ROYGBIV). Each color has a different wavelength or frequency.\n\n2. **Scattering Effect**:\n   - **Shorter Wavelengths Scattered More Intensely**: Blue light has the shortest wavelengths among these colors. When it interacts with the gas molecules in the atmosphere, it scatters more strongly.\n   - **Longer Wavelengths Scattered Less Intensely**: The longer wavelengths (red, orange, yellow) scatter less easily and are absorbed by the Earth's atmosphere before reaching our eyes.\n\n3. **Rayleigh Scattering Equation**: This equation describes how much light of a given wavelength is scattered in all directions:\n   \\[\n   I_{\\text{scattered}} = 4\\pi \\sigma n_0 c \\frac{\\lambda^2}{c^2} e^{-\\sigma n_0 h c / (k T)}\n   \\]\n   where:\n   - \\(I_{\\text{scattered}}\\) is the scattered intensity,\n   - \\(\\sigma\\) is the molar scattering cross-section,\n   - \\(n_0\\) is the density of gas molecules,\n   - \\(c\\) is the speed of light,\n   - \\(\\lambda\\) is the wavelength of the light,\n   - \\(h\\) is Planck's constant,\n   - \\(T\\) is the temperature of the gas.\n\n4. **Result**: Since blue light scatters more, it is reflected back towards us and our eyes perceive this scattered light as the color we see when we look up at the sky.\n\n5. **Absorption**: While some blue light is scattered, most of it is absorbed by gases like nitrogen and oxygen in the atmosphere before reaching us.\n\n6. **Observation**: This combined effect results in the daytime sky appearing predominantly blue because our eyes receive more scattered blue light than red light.\n\nThe sun appears yellowish or orange because its surface is very hot (about 5,500 degrees Celsius) and most of its light is absorbed by the sun before reaching Earth's atmosphere.","done":true,"done_reason":"stop","context":[151644,8948,198,2610,525,1207,16948,11,3465,553,54364,14817,13,1446,525,264,10950,17847,13,151645,198,151644,872,198,10234,374,279,12884,6303,30,151645,198,151644,77091,198,785,12884,7952,6303,4152,311,458,28293,24844,3881,438,13255,62969,71816,13,3197,39020,16211,1526,9237,594,16566,11,432,33906,5257,34615,323,15797,18730,429,44477,279,3100,304,678,17961,382,8420,594,1246,432,4278,1447,16,13,3070,75683,315,8658,95518,8059,4145,17167,315,264,2088,315,7987,11,2670,2518,11,18575,11,13753,11,6176,11,6303,11,1257,7836,11,323,79736,320,51465,5381,3090,568,8886,1894,702,264,2155,45306,476,11639,382,17,13,3070,3326,30336,13449,334,510,256,481,3070,12472,261,467,34861,82,2463,21924,4398,1333,60032,95518,8697,3100,702,279,39143,92859,4221,1493,7987,13,3197,432,83161,448,279,6819,34615,304,279,16566,11,432,1136,10175,803,16510,624,256,481,3070,6583,261,467,34861,82,2463,21924,9668,1333,60032,95518,576,5021,92859,320,1151,11,18575,11,13753,8,44477,2686,6707,323,525,41001,553,279,9237,594,16566,1573,18739,1039,6414,382,18,13,3070,29187,62969,2463,30336,84670,95518,1096,23606,16555,1246,1753,3100,315,264,2661,45306,374,36967,304,678,17961,510,256,1124,9640,256,358,15159,59,1318,90,2388,21924,3417,284,220,19,59,2493,1124,24912,308,62,15,272,1124,37018,35702,12935,61,17,15170,66,61,17,92,384,87210,59,24912,308,62,15,305,272,608,320,74,350,10569,256,1124,921,256,1380,510,256,481,17767,40,15159,59,1318,90,2388,21924,3417,57758,374,279,36967,20612,345,256,481,1124,11520,24912,57758,374,279,296,7417,71816,5312,21599,345,256,481,17767,77,62,15,57758,374,279,17457,315,6819,34615,345,256,481,17767,66,57758,374,279,4628,315,3100,345,256,481,1124,11520,12935,57758,374,279,45306,315,279,3100,345,256,481,17767,71,57758,374,9680,377,594,6783,345,256,481,17767,51,57758,374,279,9315,315,279,6819,382,19,13,3070,2077,95518,8704,6303,3100,1136,10175,803,11,432,374,25911,1182,6974,601,323,1039,6414,44393,419,36967,3100,438,279,1894,582,1490,979,582,1401,705,518,279,12884,382,20,13,3070,27778,65081,95518,5976,1045,6303,3100,374,36967,11,1429,315,432,374,41001,553,44512,1075,46403,323,23552,304,279,16566,1573,18739,601,382,21,13,3070,37763,367,95518,1096,10856,2456,3059,304,279,61082,12884,25377,46804,6303,1576,1039,6414,5258,803,36967,6303,3100,1091,2518,3100,382,785,7015,7952,13753,812,476,18575,1576,1181,7329,374,1602,4017,320,9096,220,20,11,20,15,15,12348,61347,8,323,1429,315,1181,3100,374,41001,553,279,7015,1573,18739,9237,594,16566,13],"total_duration":60367864277,"load_duration":1732457570,"prompt_eval_count":35,"prompt_eval_duration":2998576306,"eval_count":489,"eval_duration":54983324238}curl http://localhost:11434/api/generate -d   0.01s user 0.01s system 0% cpu 1:00.38 total
```

Server side log:

```
time=2026-04-26T21:52:35.028-07:00 level=INFO source=server.go:444 msg="starting runner" cmd="/usr/local/Cellar/ollama/0.21.2_1/libexec/ollama runner --model /Users/ly232/.ollama/models/blobs/sha256-4a188102020e9c9530b687fd6400f775c45e90a0d7baafe65bd0a36963fbb7ba --port 50506"
time=2026-04-26T21:52:35.037-07:00 level=INFO source=sched.go:484 msg="system memory" total="32.0 GiB" free="15.7 GiB" free_swap="0 B"
time=2026-04-26T21:52:35.037-07:00 level=INFO source=server.go:511 msg="loading model" "model layers"=37 requested=-1
time=2026-04-26T21:52:35.038-07:00 level=INFO source=device.go:245 msg="model weights" device=CPU size="1.8 GiB"
time=2026-04-26T21:52:35.038-07:00 level=INFO source=device.go:256 msg="kv cache" device=CPU size="144.0 MiB"
time=2026-04-26T21:52:35.038-07:00 level=INFO source=device.go:272 msg="total memory" size="1.9 GiB"
time=2026-04-26T21:52:35.072-07:00 level=INFO source=runner.go:965 msg="starting go runner"
time=2026-04-26T21:52:35.072-07:00 level=INFO source=ggml.go:104 msg=system CPU.0.SSE3=1 CPU.0.SSSE3=1 CPU.0.LLAMAFILE=1 compiler=cgo(clang)
time=2026-04-26T21:52:35.074-07:00 level=INFO source=runner.go:1001 msg="Server listening on 127.0.0.1:50506"
time=2026-04-26T21:52:35.084-07:00 level=INFO source=runner.go:895 msg=load request="{Operation:commit LoraPath:[] Parallel:1 BatchSize:512 FlashAttention:Auto KvSize:4096 KvCacheType: NumThreads:8 GPULayers:[] MultiUserCache:false ProjectorPath: MainGPU:0 UseMmap:false}"
time=2026-04-26T21:52:35.084-07:00 level=INFO source=server.go:1364 msg="waiting for llama runner to start responding"
time=2026-04-26T21:52:35.084-07:00 level=INFO source=server.go:1398 msg="waiting for server to become available" status="llm server loading model"
llama_model_loader: loaded meta data with 35 key-value pairs and 434 tensors from /Users/ly232/.ollama/models/blobs/sha256-4a188102020e9c9530b687fd6400f775c45e90a0d7baafe65bd0a36963fbb7ba (version GGUF V3 (latest))
llama_model_loader: Dumping metadata keys/values. Note: KV overrides do not apply in this output.
llama_model_loader: - kv   0:                       general.architecture str              = qwen2
llama_model_loader: - kv   1:                               general.type str              = model
llama_model_loader: - kv   2:                               general.name str              = Qwen2.5 Coder 3B Instruct
llama_model_loader: - kv   3:                           general.finetune str              = Instruct
llama_model_loader: - kv   4:                           general.basename str              = Qwen2.5-Coder
llama_model_loader: - kv   5:                         general.size_label str              = 3B
llama_model_loader: - kv   6:                            general.license str              = other
llama_model_loader: - kv   7:                       general.license.name str              = qwen-research
llama_model_loader: - kv   8:                       general.license.link str              = https://huggingface.co/Qwen/Qwen2.5-C...
llama_model_loader: - kv   9:                   general.base_model.count u32              = 1
llama_model_loader: - kv  10:                  general.base_model.0.name str              = Qwen2.5 Coder 3B
llama_model_loader: - kv  11:          general.base_model.0.organization str              = Qwen
llama_model_loader: - kv  12:              general.base_model.0.repo_url str              = https://huggingface.co/Qwen/Qwen2.5-C...
llama_model_loader: - kv  13:                               general.tags arr[str,6]       = ["code", "codeqwen", "chat", "qwen", ...
llama_model_loader: - kv  14:                          general.languages arr[str,1]       = ["en"]
llama_model_loader: - kv  15:                          qwen2.block_count u32              = 36
llama_model_loader: - kv  16:                       qwen2.context_length u32              = 32768
llama_model_loader: - kv  17:                     qwen2.embedding_length u32              = 2048
llama_model_loader: - kv  18:                  qwen2.feed_forward_length u32              = 11008
llama_model_loader: - kv  19:                 qwen2.attention.head_count u32              = 16
llama_model_loader: - kv  20:              qwen2.attention.head_count_kv u32              = 2
llama_model_loader: - kv  21:                       qwen2.rope.freq_base f32              = 1000000.000000
llama_model_loader: - kv  22:     qwen2.attention.layer_norm_rms_epsilon f32              = 0.000001
llama_model_loader: - kv  23:                          general.file_type u32              = 15
llama_model_loader: - kv  24:                       tokenizer.ggml.model str              = gpt2
llama_model_loader: - kv  25:                         tokenizer.ggml.pre str              = qwen2
llama_model_loader: - kv  26:                      tokenizer.ggml.tokens arr[str,151936]  = ["!", "\"", "#", "$", "%", "&", "'", ...
llama_model_loader: - kv  27:                  tokenizer.ggml.token_type arr[i32,151936]  = [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, ...
llama_model_loader: - kv  28:                      tokenizer.ggml.merges arr[str,151387]  = ["Ġ Ġ", "ĠĠ ĠĠ", "i n", "Ġ t",...
llama_model_loader: - kv  29:                tokenizer.ggml.eos_token_id u32              = 151645
llama_model_loader: - kv  30:            tokenizer.ggml.padding_token_id u32              = 151643
llama_model_loader: - kv  31:                tokenizer.ggml.bos_token_id u32              = 151643
llama_model_loader: - kv  32:               tokenizer.ggml.add_bos_token bool             = false
llama_model_loader: - kv  33:                    tokenizer.chat_template str              = {%- if tools %}\n    {{- '<|im_start|>...
llama_model_loader: - kv  34:               general.quantization_version u32              = 2
llama_model_loader: - type  f32:  181 tensors
llama_model_loader: - type q4_K:  216 tensors
llama_model_loader: - type q6_K:   37 tensors
print_info: file format = GGUF V3 (latest)
print_info: file type   = Q4_K - Medium
print_info: file size   = 1.79 GiB (4.99 BPW) 
load: printing all EOG tokens:
load:   - 151643 ('<|endoftext|>')
load:   - 151645 ('<|im_end|>')
load:   - 151662 ('<|fim_pad|>')
load:   - 151663 ('<|repo_name|>')
load:   - 151664 ('<|file_sep|>')
load: special tokens cache size = 22
load: token to piece cache size = 0.9310 MB
print_info: arch             = qwen2
print_info: vocab_only       = 0
print_info: no_alloc         = 0
print_info: n_ctx_train      = 32768
print_info: n_embd           = 2048
print_info: n_embd_inp       = 2048
print_info: n_layer          = 36
print_info: n_head           = 16
print_info: n_head_kv        = 2
print_info: n_rot            = 128
print_info: n_swa            = 0
print_info: is_swa_any       = 0
print_info: n_embd_head_k    = 128
print_info: n_embd_head_v    = 128
print_info: n_gqa            = 8
print_info: n_embd_k_gqa     = 256
print_info: n_embd_v_gqa     = 256
print_info: f_norm_eps       = 0.0e+00
print_info: f_norm_rms_eps   = 1.0e-06
print_info: f_clamp_kqv      = 0.0e+00
print_info: f_max_alibi_bias = 0.0e+00
print_info: f_logit_scale    = 0.0e+00
print_info: f_attn_scale     = 0.0e+00
print_info: n_ff             = 11008
print_info: n_expert         = 0
print_info: n_expert_used    = 0
print_info: n_expert_groups  = 0
print_info: n_group_used     = 0
print_info: causal attn      = 1
print_info: pooling type     = -1
print_info: rope type        = 2
print_info: rope scaling     = linear
print_info: freq_base_train  = 1000000.0
print_info: freq_scale_train = 1
print_info: n_ctx_orig_yarn  = 32768
print_info: rope_yarn_log_mul= 0.0000
print_info: rope_finetuned   = unknown
print_info: model type       = 3B
print_info: model params     = 3.09 B
print_info: general.name     = Qwen2.5 Coder 3B Instruct
print_info: vocab type       = BPE
print_info: n_vocab          = 151936
print_info: n_merges         = 151387
print_info: BOS token        = 151643 '<|endoftext|>'
print_info: EOS token        = 151645 '<|im_end|>'
print_info: EOT token        = 151645 '<|im_end|>'
print_info: PAD token        = 151643 '<|endoftext|>'
print_info: LF token         = 198 'Ċ'
print_info: FIM PRE token    = 151659 '<|fim_prefix|>'
print_info: FIM SUF token    = 151661 '<|fim_suffix|>'
print_info: FIM MID token    = 151660 '<|fim_middle|>'
print_info: FIM PAD token    = 151662 '<|fim_pad|>'
print_info: FIM REP token    = 151663 '<|repo_name|>'
print_info: FIM SEP token    = 151664 '<|file_sep|>'
print_info: EOG token        = 151643 '<|endoftext|>'
print_info: EOG token        = 151645 '<|im_end|>'
print_info: EOG token        = 151662 '<|fim_pad|>'
print_info: EOG token        = 151663 '<|repo_name|>'
print_info: EOG token        = 151664 '<|file_sep|>'
print_info: max token length = 256
load_tensors: loading model tensors, this can take a while... (mmap = false)
load_tensors:          CPU model buffer size =  1834.82 MiB
llama_context: constructing llama_context
llama_context: n_seq_max     = 1
llama_context: n_ctx         = 4096
llama_context: n_ctx_seq     = 4096
llama_context: n_batch       = 512
llama_context: n_ubatch      = 512
llama_context: causal_attn   = 1
llama_context: flash_attn    = auto
llama_context: kv_unified    = false
llama_context: freq_base     = 1000000.0
llama_context: freq_scale    = 1
llama_context: n_ctx_seq (4096) < n_ctx_train (32768) -- the full capacity of the model will not be utilized
llama_context:        CPU  output buffer size =     0.59 MiB
llama_kv_cache:        CPU KV buffer size =   144.00 MiB
llama_kv_cache: size =  144.00 MiB (  4096 cells,  36 layers,  1/1 seqs), K (f16):   72.00 MiB, V (f16):   72.00 MiB
llama_context: Flash Attention was auto, set to enabled
llama_context:        CPU compute buffer size =   304.75 MiB
llama_context: graph nodes  = 1231
llama_context: graph splits = 1
time=2026-04-26T21:52:36.341-07:00 level=INFO source=server.go:1402 msg="llama runner started in 1.30 seconds"
time=2026-04-26T21:52:36.341-07:00 level=INFO source=sched.go:561 msg="loaded runners" count=1
time=2026-04-26T21:52:36.341-07:00 level=INFO source=server.go:1364 msg="waiting for llama runner to start responding"
time=2026-04-26T21:52:36.341-07:00 level=INFO source=server.go:1402 msg="llama runner started in 1.30 seconds"
[GIN] 2026/04/26 - 21:53:34 | 200 |          1m0s |       127.0.0.1 | POST     "/api/generate"
```

Check Ollama server state with:

```
ollama ps
NAME                ID              SIZE      PROCESSOR    CONTEXT    UNTIL              
qwen2.5-coder:3b    f72c60cabf62    2.1 GB    100% CPU     4096       4 minutes from now 
```

# Install Claude Code

```
npm install -g @anthropic-ai/claude-code
```

Add the following to `~/.zshrc` and `~/.bashrc`:

```
export ANTHROPIC_BASE_URL="http://localhost:11434"
export ANTHROPIC_API_KEY="ollama" # Ollama ignores the key but the CLI requires a string
```

# Launch Claude Code

```
claude --model qwen2.5-coder:3b
```

Example results:

```
ly232@iMacPro chat-app % claude --model qwen2.5-coder:3b
╭─── Claude Code v2.1.119 ─────────────────────────────────────────────────────────────────────────────────────╮
│                                          │ Tips for getting started                                          │
│               Welcome back!              │ Run /init to create a CLAUDE.md file with instructions for Claude │
│                                          │ ───────────────────────────────────────────────────────────────── │
│                  ▐▛███▜▌                 │ Recent activity                                                   │
│                 ▝▜█████▛▘                │ No recent activity                                                │
│                   ▘▘ ▝▝                  │                                                                   │
│                                          │                                                                   │
│   qwen2.5-coder:3b · API Usage Billing   │                                                                   │
│            ~/github/chat-app             │                                                                   │
╰──────────────────────────────────────────────────────────────────────────────────────────────────────────────╯

❯ /model                                                                                                                                                                                                                                                                  
  ⎿  Set model to qwen2.5-coder:3b
                                                                                                                                                                                                                                                                          
❯ read README.md and tell me how to start chat server locally.                                                                                                                                                                                                            
                                                                                                                                                                                                                                                                        
⏺ {                                                                                                                                                                                                                                                                       
    "name": "read",                                                                                                                                                                                                                                                     
    "arguments": {                                                                                                                                                                                                                                                        
      "file_path": "README.md"                                                                                                                                                                                                                                            
    }                                                                                                                                                                                                                                                                     
  }                                                                                                                                                                                                                                                                       
                                                                                                                                                                                                                                                                          
✻ Crunched for 9m 5s                                                                                                                                                                                                                                                      
                                                                                                                                                                                                                                                                          
※ recap: The user is coming back. Recap the overall goal, which involves completing the current task of coding a web application with Flask and React. The next action is to ensure that the code is well-written and follows best practices for maintainability and      
  scalability. (disable recaps in /config)
                                                                                                                                                                                                                                                                          
──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
❯                                                
──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
  Press Ctrl-C again to exit                                                                                                                                                                                                                                              
                                                                                                                                                                                                                                                                          
Resume this session with:                                                                                                                                                                                                                                                 
claude --resume 291ef50c-0547-4a5d-83fc-19b525bdd668                                                                                                                                                                                                                      
ly232@iMacPro chat-app % 
```
