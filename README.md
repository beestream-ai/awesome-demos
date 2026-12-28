# Awesome Beestream Demos

> Fly through the solar system, land a rocket, look inside the brain of a fly, or print a photograph from a sentence. All of it is Java, running on your own GPU.

These demos are made with [TornadoVM](https://github.com/beehive-lab/TornadoVM), which compiles Java for the GPU while the program runs, and with the projects of the [Beestream](https://beestream.ai) stack [built on top of it](#the-projects-behind-the-demos).

<table>
<tr>
<td width="33%"><a href="https://github.com/kotselidis/our-juniverse"><img src="https://raw.githubusercontent.com/kotselidis/our-juniverse/main/media/hands.jpg" alt="Two hands made of stars, turning Saturn"></a><br><b>Our Juniverse</b></td>
<td width="33%"><a href="https://github.com/mikepapadim/tower-catch"><img src="https://raw.githubusercontent.com/mikepapadim/tower-catch/main/media/page.jpg" alt="A rocket comes down to the tower, with green lines for its possible futures"></a><br><b>Tower Catch</b></td>
<td width="33%"><a href="https://github.com/kotselidis/planets-heartbeat"><img src="https://raw.githubusercontent.com/kotselidis/planets-heartbeat/main/media/live.jpg" alt="The Earth as a glass ball with waves inside"></a><br><b>The Planet's Heartbeat</b></td>
</tr>
<tr>
<td width="33%"><a href="https://github.com/kotselidis/what-if"><img src="https://raw.githubusercontent.com/kotselidis/what-if/main/media/split.jpg" alt="Two islands at night, side by side"></a><br><b>What If? The Cookie Island</b></td>
<td width="33%"><a href="https://github.com/kotselidis/edit-the-universe"><img src="https://raw.githubusercontent.com/kotselidis/edit-the-universe/main/media/collision.jpg" alt="Two galaxies collide, in four pictures"></a><br><b>Edit the Universe</b></td>
<td width="33%"><a href="https://github.com/kotselidis/a-brain-in-a-jar"><img src="https://raw.githubusercontent.com/kotselidis/a-brain-in-a-jar/main/media/sugar.jpg" alt="The brain of a fly, lit up by the taste of sugar"></a><br><b>A Brain in a JAR</b></td>
</tr>
</table>

## Where to start

| You have | Try first |
|---|---|
| A Mac with Apple silicon | [Our Juniverse](https://github.com/kotselidis/our-juniverse), or [Inferno4j](https://github.com/mikepapadim/inferno4j) if you want to shoot something |
| Linux with an NVIDIA GPU | [Tower Catch](https://github.com/mikepapadim/tower-catch) or [Dream Arcade](https://github.com/mikepapadim/dream-arcade) |
| No GPU | [The map of 70,000 images](https://mikepapadim.github.io/tornadovm-cuda-stack/map/), in your browser, or [jHive](https://github.com/mikepapadim/jhive) with `--cpu` |
| A room full of people | [Beat the Machine](https://github.com/kotselidis/beat-the-machine) or [jHive](https://github.com/mikepapadim/jhive) |
| Only a few minutes | [The recordings of twenty demos](https://github.com/mikepapadim/java-gpu-ai-demos) on one page |

## Contents

- [One-command demos](#one-command-demos)
  - [Space, sky and Earth](#space-sky-and-earth)
  - [Games and living things](#games-and-living-things)
  - [Pictures, film and drawing](#pictures-film-and-drawing)
  - [Cities and people](#cities-and-people)
  - [See how it works inside](#see-how-it-works-inside)
- [Minecraft mod](#minecraft-mod)
- [Language models, agents and RAG](#language-models-agents-and-rag)
- [NVIDIA CUDA from Java](#nvidia-cuda-from-java)
- [Faster Java libraries](#faster-java-libraries)
- [Tools for developers](#tools-for-developers)
- [Code from talks](#code-from-talks)
- [The projects behind the demos](#the-projects-behind-the-demos)
- [Contributing](#contributing)

## One-command demos

Install [JBang](https://www.jbang.dev/download/), paste the command, and open the address that it prints. There is nothing to clone, and JBang fetches Java if you do not have it.

Under each demo you see where it runs:

- **Mac** means Apple silicon, with nothing else to install.
- **Linux + NVIDIA** means x86-64, the NVIDIA driver and the CUDA toolkit.

These are the computers that each demo has been tested on. Many also include the driver for the other one, but nobody has tried it yet; if you do, tell the author how it went.

### Space, sky and Earth

**[Our Juniverse](https://github.com/kotselidis/our-juniverse)**<br>
The real solar system as it stands tonight: 460 moons and 1.6 million asteroids, each where it is right now. Look up the sky above your town on the day you were born, ride along with Voyager, or take over from Neil Armstrong and land on the Moon yourself. A narrator tells the whole story, from the Big Bang to the end of the Sun.

```bash
jbang juniverse@kotselidis/our-juniverse
```

<sub>**Mac** · about 480 MB at the first start · TornadoVM, jinfer, Quarkus</sub>

**[Tower Catch](https://github.com/mikepapadim/tower-catch)**<br>
Launch a Starship and catch both stages with the arms of the tower. Switch off engines, add a storm, or fly the last 450 metres by hand. Green lines show 4,096 possible futures, and how many of them end in the arms. Two small neural networks are the pilots, and they learned on many millions of simulated flights.

```bash
jbang catch@mikepapadim/tower-catch
```

<sub>**Linux + NVIDIA** · 2.7 GB more for commands in plain words · TornadoVM, jitNN, jinfer, Quarkus</sub>

**[Edit the Universe](https://github.com/kotselidis/edit-the-universe)**<br>
A galaxy of 800,000 stars turns, held together by one short Java method. Change the method, and the galaxy obeys the new law of gravity a moment later. Or make a wish, such as "make gravity beat like a heart", and a language model writes the Java. Then send in a second galaxy and watch the two collide.

```bash
jbang universe@kotselidis/edit-the-universe
```

<sub>**Mac** · wishes need a model that you download yourself, from 2.5 GB · TornadoVM, jitLLM, Quarkus</sub>

**[The Planet's Heartbeat](https://github.com/kotselidis/planets-heartbeat)**<br>
The Earth as a ball of glass that trembles with the live signals of about 330 seismic stations. A neural network listens to all of them and finds earthquakes by itself, and you see the waves run through the planet and bounce off its core. If today is quiet, replay Japan 2011. A demo, not a warning system.

```bash
jbang heartbeat@kotselidis/planets-heartbeat
```

<sub>**Mac** · needs the internet · TornadoVM, jitNN, Quarkus</sub>

**[Next Strike](https://github.com/mikepapadim/next-strike)**<br>
Where will lightning strike in the next hour? A recorded thunderstorm rolls over Athens on a 3D globe, seen by a weather satellite. A neural network marks in violet where it expects lightning, and then the real lightning shows whether it was right.

```bash
jbang strike@mikepapadim/next-strike
```

<sub>**Linux + NVIDIA** · TornadoVM, jitNN, Quarkus</sub>

**[Rain Ahead](https://github.com/mikepapadim/rain-ahead)**<br>
Pick a storm, or the radar over the United States right now, and a neural network imagines eight possible next hours. Click on a town to see how many of them bring rain there.

```bash
jbang rain@mikepapadim/rain-ahead
```

<sub>**Linux + NVIDIA** · TornadoVM, jitNN, Quarkus</sub>

### Games and living things

**[Inferno4j](https://github.com/mikepapadim/inferno4j)**<br>
An old-school shooter with new light. Every picture is ray traced: lamps throw shadows, a fireball lights up the corridor it flies through, and light goes around corners. A neural network cleans up the grain. It has 36 levels, with monsters and sound, from the free game Freedoom.

```bash
jbang inferno@mikepapadim/inferno4j
```

<sub>**Mac or Linux + NVIDIA** · 24 MB at the first start · TornadoVM, jitNN, Quarkus</sub>

**[Dream Arcade](https://github.com/mikepapadim/dream-arcade)**<br>
Play a brick game that does not exist. No code moves the ball or breaks the bricks: a neural network looks at the last four frames and the key you hold, and makes up the next one, 30 times a second.

```bash
jbang dream@mikepapadim/dream-arcade
```

<sub>**Linux + NVIDIA** · TornadoVM, jitNN, Quarkus</sub>

**[What If? The Cookie Island](https://github.com/kotselidis/what-if)**<br>
Eight million little monsters play rock, paper, scissors for cookies. All start equal, and soon a few are very rich by luck alone. Change the house rules, in Java or in plain words, and history splits: two islands side by side, with the same monsters and the same luck, and only your rule is different.

```bash
jbang whatif@kotselidis/what-if
```

<sub>**Mac** · 88 MB at the first start; plain words need a model that you download yourself, from 2.5 GB · TornadoVM, Apache Iceberg, jitSQL, jitCast, jitLLM, Quarkus</sub>

**[Beat the Machine](https://github.com/kotselidis/beat-the-machine)**<br>
A line stops in the middle. Draw what happens next, and play against four forecasting models, from Datadog, Mistral AI, Amazon and Google. Then the truth comes in, hour by hour. Good on a stage: a whole room can play on their phones.

```bash
jbang beat@kotselidis/beat-the-machine
```

<sub>**Mac** · 1.26 GB at the first start · TornadoVM, jitCast, Quarkus</sub>

**[jHive](https://github.com/mikepapadim/jhive)**<br>
A million glowing dots that everyone in the room moves together, each from their own browser. Draw a heart and they form it, type "write JAVA in gold" and they spell it. Meanwhile, a small neural network learns your drawings.

```bash
jbang jhive@mikepapadim/jhive
```

<sub>**Linux + NVIDIA, or a smaller swarm on the CPU** · about 760 MB at the first start · TornadoVM, jitNN, jinfer, LangChain4j, Quarkus</sub>

**[A Brain in a JAR](https://github.com/kotselidis/a-brain-in-a-jar)**<br>
Every neuron in the brain of a fruit fly, 138,639 of them with 15 million connections, mapped from a real one. Give it sugar and watch the signal travel until the neuron that moves its mouth fires. Add something bitter, and it refuses.

```bash
jbang brain@kotselidis/a-brain-in-a-jar
```

<sub>**Mac** · 167 MB at the first start · TornadoVM, Quarkus</sub>

**[Learn to Walk](https://github.com/mikepapadim/learn-to-walk)**<br>
Paint a body out of muscles, and watch it learn to walk. Nobody shows it how: 2,048 creatures try at once, and the next generation takes after the best. After ten seconds the first ones stumble, and after a minute they gallop.

```bash
jbang walk@mikepapadim/learn-to-walk
```

<sub>**Linux + NVIDIA** · TornadoVM, jitNN, Quarkus</sub>

**[Living Pictures](https://github.com/mikepapadim/living-pictures)**<br>
Plant a creature. It grows from a single cell, and when you cut it in half, it heals. Nothing directs it: each cell sees only its eight neighbours and follows one small rule, which a neural network learned.

```bash
jbang living@mikepapadim/living-pictures
```

<sub>**Linux + NVIDIA** · TornadoVM, jitNN, Quarkus</sub>

### Pictures, film and drawing

**[Darkroom](https://github.com/mikepapadim/darkroom)**<br>
Describe a photograph and watch it develop, rough and red at first, then sharp and in colour. Make four drafts, print the best one large, then change it with a sentence, such as "make it a stormy night". The FLUX.2 klein image model runs in Java, on your own GPU.

```bash
jbang darkroom@mikepapadim
```

<sub>**Mac or Linux + NVIDIA, 8 GB** · 8 GB of downloads · TornadoVM, jitNN, jinfer, LangChain4j, Quarkus</sub>

**[Cut Me a Trailer](https://github.com/mikepapadim/cut-me-a-trailer)**<br>
Say "a heist film about a sandwich", and two seconds later a real film has a trailer for it: fourteen shots, new titles, music and a deep voice. Say "funnier", and it is cut again.

```bash
jbang trailer@mikepapadim/cut-me-a-trailer
```

<sub>**Linux + NVIDIA, 8 GB** · 3.6 GB at the first start · TornadoVM, jitNN, jitLLM, jinfer, LangChain4j, Quarkus</sub>

**[Hologram](https://github.com/mikepapadim/hologram)**<br>
Your webcam in 3D, from one ordinary camera. A neural network sees how far away everything is, and you can walk around the result. It works with photos, videos and paintings too.

```bash
jbang hologram@mikepapadim/hologram
```

<sub>**Linux + NVIDIA** · 99 MB at the first start · TornadoVM, jitNN, Quarkus</sub>

**[Shape the Wind](https://github.com/mikepapadim/shape-the-wind)**<br>
Draw anything and see the wind around it at once. Press "Less drag", and a neural network bends your drawing into something the wind likes. Then a simulated wind tunnel checks whether it was right.

```bash
jbang wind@mikepapadim/shape-the-wind
```

<sub>**Linux + NVIDIA** · TornadoVM, jitNN, Quarkus</sub>

**[Doodle Search](https://github.com/mikepapadim/doodle-search)**<br>
Draw something. With every stroke, a neural network names it, and the GPU compares it with a million doodles by other people to show the closest ones. There is no index: it looks at every doodle, in 1 ms.

```bash
jbang doodles@mikepapadim/doodle-search
```

<sub>**Linux + NVIDIA** · 800 MB at the first start · TornadoVM, jitNN, Micronaut</sub>

**[Finish My Doodle](https://github.com/mikepapadim/finish-my-doodle)**<br>
Draw a circle and say "cat", and a neural network finishes your drawing in twelve ways. Say "owl", and the same circle becomes twelve owls.

```bash
jbang finish@mikepapadim/finish-my-doodle
```

<sub>**Linux + NVIDIA** · TornadoVM, jitNN, Quarkus</sub>

**[Spot the Flaw](https://github.com/mikepapadim/spot-the-flaw)**<br>
Quality control that needs no training. Show it eight good parts, and it finds the bad ones on the belt and points to the dent, the bite or the missing piece, without ever having seen a bad one. Works with your camera too.

```bash
jbang flaw@mikepapadim/spot-the-flaw
```

<sub>**Linux + NVIDIA** · 89 MB at the first start · TornadoVM, jitNN, Quarkus</sub>

### Cities and people

**[Any City](https://github.com/mikepapadim/any-city)**<br>
Type "Athens, an hour before sunset", and the city rises in light, with sun and shadow in every street. The buildings come from a public dataset of 278 GB, of which it reads only the 20 MB that it needs. Neural networks guess the heights that nobody has mapped.

```bash
jbang anycity@mikepapadim/any-city
```

<sub>**Linux + NVIDIA** · 2.7 GB more for times and views in plain words · TornadoVM, Hardwood, jitNN, jinfer, Quarkus</sub>

**[Ask the City](https://github.com/mikepapadim/ask-the-city)**<br>
A year of New York by taxi, 43 million trips. Ask "late airport trips with big tips", and the city lights up and answers. The language model only turns your question into a filter; every number is counted from the trips.

```bash
jbang city@mikepapadim/ask-the-city
```

<sub>**Linux + NVIDIA, 8 GB** · 5.1 GB at the first start · TornadoVM, jitLLM, LangChain4j, Quarkus</sub>

**[Talk of the Sky](https://github.com/mikepapadim/talk-of-the-sky)**<br>
What people are writing on Bluesky right now, as a night sky. Each star is a post, and posts that mean similar things sit together, in whatever language. Type a sentence, and the posts closest in meaning light up.

```bash
jbang sky@mikepapadim/talk-of-the-sky
```

<sub>**Linux + NVIDIA** · 471 MB at the first start; needs the internet · TornadoVM, jitNN, Quarkus</sub>

### See how it works inside

**[Big Jar Bang](https://github.com/kotselidis/big-jar-bang)**<br>
The first milliseconds of a Java virtual machine, as a universe. Write a small method and watch it turn into a gold star when it is compiled. Let the garbage collector stop time, start a million virtual threads, or throw in any jar and see its classes unfold. Everything that lights up really happened in a JVM.

```bash
jbang bigjarbang@kotselidis/big-jar-bang
```

<sub>**Mac** · up to 164 MB for the narrator · TornadoVM, jinfer, Quarkus</sub>

**[Watch It Learn](https://github.com/mikepapadim/watch-it-learn)**<br>
Two neural networks learn the same picture by heart while you watch. Only the shape of their neurons differs, yet one draws the foam on the Great Wave, and the other stays a blur. Try it with a picture of your own.

```bash
jbang learn@mikepapadim/watch-it-learn
```

<sub>**Linux + NVIDIA** · TornadoVM, jitNN, Quarkus</sub>

**[Boundary Battle](https://github.com/mikepapadim/boundary-battle)**<br>
Paint some coloured dots, and six methods of machine learning colour in the rest, from nearest neighbours to a neural network. You see at a glance how each one thinks, and where it goes wrong.

```bash
jbang battle@mikepapadim/boundary-battle
```

<sub>**Linux + NVIDIA** · TornadoVM, jitNN, Quarkus</sub>

## Minecraft mod

**[VoxelFlow](https://github.com/kotselidis/voxelflow)**<br>
A mod for Minecraft: Java Edition that gives villagers a mind of their own. Talk to them, by voice if you like, and each one answers in character. Tell one a story, and it grows with every retelling until it comes back to you. They learn whose warnings to believe, and whole crowds find their way together on the GPU. Everything runs on your computer.

<sub>**Mac**, with an installer · can be built for Linux · up to 1.9 GB of models · TornadoVM, jitLLM, jitNN, jinfer</sub>

## Language models, agents and RAG

For developers who want a language model inside their own Java application, without Python and without a cloud service.

- **[Ask Java](https://github.com/mikepapadim/ask-java)** - Ask a question about Java, and the answer comes with the JEPs it is based on. The page shows every step, from the search through 8,290 paragraphs to the load of the GPU. Both models, the search index and the web app are one Java process. Needs an NVIDIA GPU with 24 GB. *jitLLM, JVector, LangChain4j, Quarkus.*
- **[Spring AI agents on a GPU](https://github.com/mikepapadim/spring-ai-gpu-on-jvm-jitllm)** - Three agents and a router that picks one: a JVM Doctor that examines the JVM it lives in, a Code Reviewer that compiles and runs Java, and a JEP Librarian. You see which tools they call, and approve the risky ones. Needs an NVIDIA GPU with 24 GB, or 12 GB with a smaller model. *jitLLM, Spring AI.*
- **[jitLLM + Spring AI examples](https://github.com/mikepapadim/jitllm-spring-ai-examples)** - The place to begin with your own code: seven small examples, from a first chat to memory, tool calling, answers as Java records, and reasoning. *jitLLM, Spring AI.*
- **[System One + System Two](https://github.com/mikepapadim/jitllm-jev-demo)** - The help desk of a conference. One model decides how urgent each message is and who should get it, without writing a word. Only then does it draft replies to the harmless ones; emergencies and angry people go to humans. Needs an NVIDIA GPU. *jitLLM.*

## NVIDIA CUDA from Java

How close can plain Java come to the hardware? These need Linux and an NVIDIA GPU.

- **[The CUDA stack from Java](https://github.com/mikepapadim/tornadovm-cuda-stack)** - Words dissolve in a fluid, 70,000 images sort themselves into groups, and a wall of 20 tests lights up, each only when its result is right. The [map of the images](https://mikepapadim.github.io/tornadovm-cuda-stack/map/) also opens in any browser. The first start downloads 2 to 3 GB. Start with `jbang ink@mikepapadim/tornadovm-cuda-stack`.
- **[TornadoVM on NVIDIA CUDA](https://github.com/mikepapadim/tornadovm-devoxx2026-cuda-demos)** - 23 demos, from a first hello to tensor cores and CUDA Tile. Each Java kernel stands next to a hand-written one in CUDA C++, with measurements that explain the difference.
- **[Java × MathDx Tile](https://github.com/mikepapadim/tornadovm-mathdx-tile-demo)** - NVIDIA's math libraries for solving equations, multiplying matrices and Fourier transforms, compiled right into kernels written in Java, and raced against NVIDIA's own C++ samples.

## Faster Java libraries

Libraries that Java developers already use, with their slow parts moved to the GPU and the results compared with the original.

- **[BioJava](https://github.com/mikepapadim/biojava-tornadovm-extensions)** - Compares proteins and measures their surface. The classes drop in for those of BioJava and return exactly the same results. Two million comparisons take 0.6 seconds on an RTX 4090.
- **[BoofCV](https://github.com/mikepapadim/boofcv-tornadovm-proto)** - Blurs images and finds edges. Your call to BoofCV stays as it is. Proof of concept.
- **[JGraphT](https://github.com/mikepapadim/jgrapht-tornadovm-proto)** - Runs PageRank, which finds the important nodes of a network, on large graphs. Proof of concept.
- **[NeqSim](https://github.com/mikepapadim/neqsim-tornadovm-proto)** - Works out how mixtures of gases split into gas and liquid, for many conditions at once. Proof of concept.

## Tools for developers

For when you write your own GPU code in Java and want to know what happens to it.

- **[tcirviz](https://github.com/mikepapadim/tornadovm-tcirviz)** - Type a Java kernel and watch it become GPU code, one compiler stage at a time. Click any line to follow it all the way to CUDA, OpenCL, Metal or HIP. No GPU needed.
- **[TornadoVM CUDA debugger](https://github.com/mikepapadim/tornadovm-cuda-debugger)** - Stop inside a running kernel, look at a single GPU thread, and find races and bad memory accesses. In the terminal, the browser or VS Code.
- **[TornadoVM Bytecode Analyzer](https://github.com/mikepapadim/tornadovm-bytecode-analyzer)** - Shows from a log how data moves between tasks, and when memory is allocated and freed.
- **[TornadoVMPulse](https://github.com/mikepapadim/TornadoVMPulse)** - Turns the profiler's log into charts of time, copies, memory and power.
- **[Kernel Static Analyzer](https://github.com/mikepapadim/kernel_analyzer_tornadovm)** - Reads an OpenCL kernel and points out what may slow it down, without running it.

## Code from talks

The older ones need the TornadoVM version of their time.

- **[Devoxx Belgium 2026](https://github.com/mikepapadim/demoDevoxx)** - "Tap into the NVIDIA ecosystem from Java": Java kernels, NVIDIA libraries and a language model, one script for each part of the talk.
- **[JCON](https://github.com/mikepapadim/jcon-gen-ai-demo)** - The smallest possible start: add two vectors on the GPU.
- **[Devoxx 2025](https://github.com/mikepapadim/devoxx25-demo-gpullama3-langchain4j)** - Llama 3 in Java with LangChain4j: chat, memory, streaming and agents. It uses GPULlama3.java, which is now jitLLM.
- **[Devoxx 2024](https://github.com/mikepapadim/devoxx2024)** - The TornadoVM Tensor API, and how to hand tensors to ONNX Runtime.

## The projects behind the demos

**The base**

- **[TornadoVM](https://github.com/beehive-lab/TornadoVM)** - Compiles Java methods for the GPU while the program runs, for NVIDIA, AMD, Intel and Apple.

**AI**

- **[jitNN](https://github.com/beestream-ai/jitNN)** - Build, train and run neural networks in Java.
- **[jitLLM](https://github.com/beehive-lab/jitllm)** - Run language models inside your Java application, or serve them to others.
- **[jitCast](https://github.com/beestream-ai/jitCast)** - Forecast time series with foundation models, without training them first.
- **[jitJVector](https://github.com/beestream-ai/jitJVector)** - Builds the index for vector search on the GPU, in the same format as JVector.

**Data**

- **[Beestream](https://github.com/beestream-ai/beestream)** - Moves heavy work of Spark, Flink, Trino, Iceberg, Paimon and Fluss to the GPU, and hands back what it cannot do exactly.
- **[jitSQL](https://github.com/beestream-ai/jitSQL)** - A SQL engine in Java, for the GPU and the CPU.
- **[jitIceberg](https://github.com/beestream-ai/jitIceberg)** - Reads, compacts and cleans up Apache Iceberg tables on the GPU.
- **[jitPaimon](https://github.com/beestream-ai/jitPaimon)** - Compacts Apache Paimon tables on the GPU.
- **[flink-jitsql](https://github.com/beestream-ai/flink-jitsql)** - Runs parts of ordinary Flink SQL on the GPU, with no change to the query.
- **[spark-jitudf](https://github.com/beestream-ai/spark-jitudf)** - Compiles your own Spark functions for the GPU, also those with loops.

## Contributing

Built something with one of these projects? Open a pull request that adds it to the section that fits. Say in two or three sentences what people see and what they can do, then where you tested it, what it downloads, and which projects it uses.

## License

This list is under the [Apache License 2.0](LICENSE). Each demo has its own license; see its repository.
