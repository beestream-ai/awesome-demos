# Awesome Beestream Demos

> Demos of GPU computing and AI in Java, built with [TornadoVM](https://github.com/beehive-lab/TornadoVM), [jitNN](https://github.com/beestream-ai/jitNN), [jitLLM](https://github.com/beehive-lab/jitllm) and the rest of the [Beestream](https://beestream.ai) stack.

New here? Start with [Inferno4j](https://github.com/mikepapadim/inferno4j) if you have a Mac with Apple silicon, or any of the [one-command demos](#one-command-demos) on Linux with an NVIDIA GPU. With no GPU at all, open the [map of 70,000 images](https://mikepapadim.github.io/tornadovm-cuda-stack/map/) in your browser.

## Contents

- [One-command demos](#one-command-demos)
  - [Games and simulations](#games-and-simulations)
  - [Drawing and images](#drawing-and-images)
  - [Live data and maps](#live-data-and-maps)
  - [See how networks learn](#see-how-networks-learn)
- [Game mods](#game-mods)
- [LLMs, agents and RAG](#llms-agents-and-rag)
- [CUDA from Java](#cuda-from-java)
- [Accelerating Java libraries](#accelerating-java-libraries)
- [Developer tools](#developer-tools)
- [Conference demos](#conference-demos)
- [The projects behind the demos](#the-projects-behind-the-demos)
- [Contributing](#contributing)

## One-command demos

These start with [JBang](https://www.jbang.dev/download/), without cloning anything. Most need Linux x86-64, an NVIDIA GPU with its driver, and the CUDA toolkit; exceptions are noted. Some download several gigabytes on the first start, so check the README of each demo first.

For recordings of eighteen of them on one page, see [java-gpu-ai-demos](https://github.com/mikepapadim/java-gpu-ai-demos).

### Games and simulations

- [Inferno4j](https://github.com/mikepapadim/inferno4j) - An old-school shooter where every picture is ray traced on the GPU and cleaned by a neural network. Also runs on Apple silicon. *TornadoVM, jitNN, Quarkus.*<br>`jbang inferno@mikepapadim/inferno4j`
- [Dream Arcade](https://github.com/mikepapadim/dream-arcade) - A brick game with no game code: a neural network imagines every frame while you play. *TornadoVM, jitNN, Quarkus.*<br>`jbang dream@mikepapadim/dream-arcade`
- [A Brain in a JAR](https://github.com/kotselidis/a-brain-in-a-jar) - Every neuron of a real fruit fly, 138,639 of them with 15 million connections. Give it sugar, and watch the signal travel until the fly wants to eat. Needs a Mac with Apple silicon. *TornadoVM, Quarkus.*<br>`jbang brain@kotselidis/a-brain-in-a-jar`
- [Our Juniverse](https://github.com/kotselidis/our-juniverse) - The real solar system tonight, with 460 moons and 1.6 million asteroids where they are right now. Then a narrator tells the whole life of the Sun, and what if it were heavy enough to explode. Or fly along with Voyager, Cassini and five other spacecraft on their real paths. Needs a Mac with Apple silicon. *TornadoVM, jinfer, Quarkus.*<br>`jbang juniverse@kotselidis/our-juniverse`
- [Big Jar Bang](https://github.com/kotselidis/big-jar-bang) - The first milliseconds of a JVM as a universe: write a small Java method and watch it become a gold star, or throw in any jar and see its classes unfold. A narrator explains one core, all cores and the GPU. Needs a Mac with Apple silicon. *TornadoVM, jinfer, Quarkus.*<br>`jbang bigjarbang@kotselidis/big-jar-bang`
- [Edit the Universe](https://github.com/kotselidis/edit-the-universe) - Change the law of gravity in Java while a galaxy of 800,000 stars turns, or make a wish and a language model writes the law. Then send in a second galaxy. Needs a Mac with Apple silicon; wishes need a model that you download yourself. *TornadoVM, jitLLM, Quarkus.*<br>`jbang universe@kotselidis/edit-the-universe`
- [What If? The Cookie Island](https://github.com/kotselidis/what-if) - Eight million little monsters play rock, paper, scissors for cookies. Change the house rules in Java or in plain words, and compare two histories side by side. Needs a Mac with Apple silicon; plain words need a model that you download yourself. *TornadoVM, jitSQL, jitCast, jitLLM, Apache Iceberg, Quarkus.*<br>`jbang whatif@kotselidis/what-if`
- [jHive](https://github.com/mikepapadim/jhive) - A million particles, shared live by everyone in the room. Draw a shape and they become it, or type a wish and a language model moves them. A smaller swarm runs without a GPU. *TornadoVM, jitNN, jinfer, LangChain4j, Quarkus.*<br>`jbang jhive@mikepapadim/jhive`
- [Beat the Machine](https://github.com/kotselidis/beat-the-machine) - Draw how a line goes on, and play against four forecasting models, alone or with a whole room on their phones. Needs a Mac with Apple silicon. *TornadoVM, jitCast, Quarkus.*<br>`jbang beat@kotselidis/beat-the-machine`
- [Learn to Walk](https://github.com/mikepapadim/learn-to-walk) - Paint a body out of muscles and watch it learn to walk, with 2,048 creatures trying at once. *TornadoVM, jitNN, Quarkus.*<br>`jbang walk@mikepapadim/learn-to-walk`
- [Living Pictures](https://github.com/mikepapadim/living-pictures) - Plant a creature that grows from a single cell and heals when you cut it: a neural cellular automaton. *TornadoVM, jitNN, Quarkus.*<br>`jbang living@mikepapadim/living-pictures`
- [Shape the Wind](https://github.com/mikepapadim/shape-the-wind) - Draw a shape, see the wind around it, and let a neural network bend it into one with less drag. *TornadoVM, jitNN, Quarkus.*<br>`jbang wind@mikepapadim/shape-the-wind`

### Drawing and images

- [Darkroom](https://github.com/mikepapadim/darkroom) - Describe a photograph and watch it develop at 1024 x 1024, then change it with a sentence. FLUX.2 klein 4B, run by Java. *TornadoVM, jitNN, jinfer, LangChain4j, Quarkus.*<br>`jbang darkroom@mikepapadim`
- [Cut Me a Trailer](https://github.com/mikepapadim/cut-me-a-trailer) - Name any kind of film, and two seconds later a real one has a trailer for it, with titles, music and a narrator. *TornadoVM, jitNN, jitLLM, jinfer, LangChain4j, Quarkus.*<br>`jbang trailer@mikepapadim/cut-me-a-trailer`
- [Hologram](https://github.com/mikepapadim/hologram) - Your webcam in 3D: a neural network sees how far away everything is, from one ordinary camera. *TornadoVM, jitNN, Quarkus.*<br>`jbang hologram@mikepapadim/hologram`
- [Doodle Search](https://github.com/mikepapadim/doodle-search) - Draw something: a neural network names it while the GPU finds lookalikes among a million doodles. *TornadoVM, jitNN, Micronaut.*<br>`jbang doodles@mikepapadim/doodle-search`
- [Finish My Doodle](https://github.com/mikepapadim/finish-my-doodle) - Draw a circle and say "cat", and a neural network finishes your drawing in twelve ways. *TornadoVM, jitNN, Quarkus.*<br>`jbang finish@mikepapadim/finish-my-doodle`
- [Spot the Flaw](https://github.com/mikepapadim/spot-the-flaw) - Show it eight good parts, and it finds the bad ones and where the flaw is, without ever having seen one. *TornadoVM, jitNN, Quarkus.*<br>`jbang flaw@mikepapadim/spot-the-flaw`

### Live data and maps

- [The Planet's Heartbeat](https://github.com/kotselidis/planets-heartbeat) - The Earth as a ball of glass that trembles with the live signals of 330 seismic stations. A neural network listens to all of them and finds earthquakes, and you see the waves run through the planet. Or replay Japan 2011. Needs a Mac with Apple silicon. *TornadoVM, jitNN, Quarkus.*<br>`jbang heartbeat@kotselidis/planets-heartbeat`
- [Ask the City](https://github.com/mikepapadim/ask-the-city) - Ask a year of New York taxi trips a question in your own words, and a 3D map answers from 43 million trips. *TornadoVM, jitLLM, LangChain4j, Quarkus.*<br>`jbang city@mikepapadim/ask-the-city`
- [Next Strike](https://github.com/mikepapadim/next-strike) - Where will lightning strike in the next hour? A neural network marks it on a 3D globe, for a recorded thunderstorm over Athens. *TornadoVM, jitNN, Quarkus.*<br>`jbang strike@mikepapadim/next-strike`
- [Rain Ahead](https://github.com/mikepapadim/rain-ahead) - Pick a storm, or the radar of right now, and a neural network imagines eight possible next hours of rain. *TornadoVM, jitNN, Quarkus.*<br>`jbang rain@mikepapadim/rain-ahead`
- [Talk of the Sky](https://github.com/mikepapadim/talk-of-the-sky) - What Bluesky is writing right now, as a night sky where posts that mean similar things sit together, in any language. *TornadoVM, jitNN, Quarkus.*<br>`jbang sky@mikepapadim/talk-of-the-sky`

### See how networks learn

- [Watch It Learn](https://github.com/mikepapadim/watch-it-learn) - Two neural networks learn your picture by heart while you watch, and only the shape of their neurons differs. *TornadoVM, jitNN, Quarkus.*<br>`jbang learn@mikepapadim/watch-it-learn`
- [Boundary Battle](https://github.com/mikepapadim/boundary-battle) - Paint coloured dots and compare how six methods, from nearest neighbours to a neural network, colour in the rest. *TornadoVM, jitNN, Quarkus.*<br>`jbang battle@mikepapadim/boundary-battle`

## Game mods

- [VoxelFlow](https://github.com/kotselidis/voxelflow) - A Fabric mod for Minecraft: Java Edition. GPU flow fields steer whole crowds, and villagers talk through a local language model, spread rumours and learn whose warnings to trust. Has an installer for Apple silicon. *TornadoVM, jitLLM, jitNN, jinfer.*

## LLMs, agents and RAG

- [Ask Java](https://github.com/mikepapadim/ask-java) - Ask a question about Java, and the answer streams back with the JEPs it comes from. Both models, the vector index and the web app share one Java process and one 24 GB GPU. *TornadoVM, jitLLM, JVector, LangChain4j, Quarkus.*
- [Spring AI agents on a GPU](https://github.com/mikepapadim/spring-ai-gpu-on-jvm-jitllm) - An agent playground where a router picks between a JVM Doctor, a Code Reviewer and a JEP Librarian, with tools, RAG and MCP. *TornadoVM, jitLLM, Spring AI.*
- [jitLLM + Spring AI examples](https://github.com/mikepapadim/jitllm-spring-ai-examples) - Seven small examples on local GGUF models: chat, streaming, system prompts, memory, tool calling, structured output and reasoning. *TornadoVM, jitLLM, Spring AI.*
- [System One + System Two](https://github.com/mikepapadim/jitllm-jev-demo) - A conference help desk where one model triages each message with typed decisions, and drafts replies only where appropriate. *TornadoVM, jitLLM.*

## CUDA from Java

- [The CUDA stack from Java](https://github.com/mikepapadim/tornadovm-cuda-stack) - A fluid, a map of 70,000 images and a wall of 20 checked tests, showing how much of NVIDIA's stack plain Java can use. The [map](https://mikepapadim.github.io/tornadovm-cuda-stack/map/) opens in any browser, with no GPU. *TornadoVM.*<br>`jbang ink@mikepapadim/tornadovm-cuda-stack`
- [TornadoVM on NVIDIA CUDA](https://github.com/mikepapadim/tornadovm-devoxx2026-cuda-demos) - Java kernels measured against hand-written CUDA C++, from a first vector add to tensor cores, CUDA Tile and flash attention. *TornadoVM, jitLLM.*
- [Java × MathDx Tile](https://github.com/mikepapadim/tornadovm-mathdx-tile-demo) - NVIDIA's cuSolverDx, cuBLASDx and cuFFTDx inlined into GPU kernels written in Java, next to NVIDIA's own C++ samples. *TornadoVM.*

## Accelerating Java libraries

- [BioJava](https://github.com/mikepapadim/biojava-tornadovm-extensions) - Drop-in GPU classes for surface area and all-pairs alignment that return the same results as BioJava. *TornadoVM.*
- [BoofCV](https://github.com/mikepapadim/boofcv-tornadovm-proto) - Proof of concept: Gaussian blur and edge detection on the GPU, behind the unchanged BoofCV blur call. *TornadoVM.*
- [JGraphT](https://github.com/mikepapadim/jgrapht-tornadovm-proto) - Proof of concept: PageRank on the GPU, compared with JGraphT's own. *TornadoVM.*
- [NeqSim](https://github.com/mikepapadim/neqsim-tornadovm-proto) - Proof of concept: batched fugacity and flash calculations for fluids, validated against NeqSim. *TornadoVM.*

## Developer tools

- [tcirviz](https://github.com/mikepapadim/tornadovm-tcirviz) - Type a Java kernel and follow it through bytecode and every compiler stage to CUDA, OpenCL, Metal or HIP. No GPU needed.
- [TornadoVM CUDA debugger](https://github.com/mikepapadim/tornadovm-cuda-debugger) - Breakpoints, per-thread inspection and sanitizers for the CUDA kernels generated from your Java code.
- [TornadoVM Bytecode Analyzer](https://github.com/mikepapadim/tornadovm-bytecode-analyzer) - Visualises task graphs, memory operations and data flow from TornadoVM bytecode logs.
- [TornadoVMPulse](https://github.com/mikepapadim/TornadoVMPulse) - Interactive charts of kernel time, data transfers, memory and power from TornadoVM profiler logs.
- [Kernel Static Analyzer](https://github.com/mikepapadim/kernel_analyzer_tornadovm) - Finds bottlenecks, branch divergence and expensive operations in OpenCL kernels.

## Conference demos

Code from talks. The older ones target the TornadoVM release of their time.

- [Devoxx Belgium 2026](https://github.com/mikepapadim/demoDevoxx) - "Tap into the NVIDIA ecosystem from Java": one-command scripts for the Hybrid API, CUDA Tile and jitLLM demos. *TornadoVM, jitLLM.*
- [JCON](https://github.com/mikepapadim/jcon-gen-ai-demo) - Small starter code that adds two vectors on the GPU. *TornadoVM.*
- [Devoxx 2025](https://github.com/mikepapadim/devoxx25-demo-gpullama3-langchain4j) - Llama 3 on the GPU through LangChain4j: chat, memory, streaming and agents. *TornadoVM, GPULlama3.java (now jitLLM), LangChain4j.*
- [Devoxx 2024](https://github.com/mikepapadim/devoxx2024) - The TornadoVM Tensor API, including passing tensors to ONNX Runtime. *TornadoVM.*

## The projects behind the demos

- [TornadoVM](https://github.com/beehive-lab/TornadoVM) - Compiles Java to GPU kernels while the program runs.
- [jitNN](https://github.com/beestream-ai/jitNN) - Deep learning in Java: training and inference.
- [jitLLM](https://github.com/beehive-lab/jitllm) - LLM inference and serving for the JVM on GPUs.
- [jitCast](https://github.com/beestream-ai/jitCast) - Time-series foundation models in Java.
- [jitJVector](https://github.com/beestream-ai/jitJVector) - JVector graph indexes built on NVIDIA GPUs.
- [jitSQL](https://github.com/beestream-ai/jitSQL) - A SQL engine in Java, on TornadoVM and the Vector API.
- [Beestream](https://github.com/beestream-ai/beestream) - GPU acceleration for the JVM data stack: Spark, Flink, Trino, Iceberg, Paimon and Fluss.
- [jitIceberg](https://github.com/beestream-ai/jitIceberg) - Apache Iceberg scans, compaction and deletes on NVIDIA GPUs.
- [jitPaimon](https://github.com/beestream-ai/jitPaimon) - Apache Paimon primary-key compaction on GPUs.
- [flink-jitsql](https://github.com/beestream-ai/flink-jitsql) - Flink SQL operators on a GPU, with no query changes.
- [spark-jitudf](https://github.com/beestream-ai/spark-jitudf) - Compiles Spark UDFs into GPU kernels.

## Contributing

Built something with one of these projects? Open a pull request that adds one line to the section that fits: a link, a sentence on what it does, and the projects it uses.

## License

This list is under the [Apache License 2.0](LICENSE). Each demo has its own license; see its repository.
