# Awesome Beestream Demos

> Fly through the solar system, land a rocket, look inside the brain of a fly, or print a photograph from a sentence. All of it is Java, running on your own GPU.

These demos are made with [TornadoVM](https://github.com/beehive-lab/TornadoVM), which compiles Java for the GPU while the program runs, and with the projects of the [Beestream](https://beestream.ai) stack [built on top of it](#the-projects-behind-the-demos).

## All demos at a glance

Click a picture to open the project. The commands that start them are [further down](#one-command-demos).

<table>
<tr>
<td width="33%" valign="top"><a href="https://github.com/kotselidis/our-juniverse"><img src="media/our-juniverse.jpg" alt="Our Juniverse"></a><br><b><a href="https://github.com/kotselidis/our-juniverse">Our Juniverse</a></b><br>The real solar system as it stands tonight, from the Big Bang to the end of the Sun<br><sub>TornadoVM, jinfer, Quarkus</sub></td>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/tower-catch"><img src="media/tower-catch.jpg" alt="Tower Catch"></a><br><b><a href="https://github.com/mikepapadim/tower-catch">Tower Catch</a></b><br>Launch a Starship and catch both stages with the arms of the tower<br><sub>TornadoVM, jitNN, jinfer, Quarkus</sub></td>
<td width="33%" valign="top"><a href="https://github.com/kotselidis/edit-the-universe"><img src="media/edit-the-universe.jpg" alt="Edit the Universe"></a><br><b><a href="https://github.com/kotselidis/edit-the-universe">Edit the Universe</a></b><br>Rewrite the law of gravity in Java while 800,000 stars obey it<br><sub>TornadoVM, jitLLM, Quarkus</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://github.com/kotselidis/planets-heartbeat"><img src="media/planets-heartbeat.jpg" alt="The Planet's Heartbeat"></a><br><b><a href="https://github.com/kotselidis/planets-heartbeat">The Planet's Heartbeat</a></b><br>Live earthquakes, found by a neural network, run through a glass Earth<br><sub>TornadoVM, jitNN, Quarkus</sub></td>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/next-strike"><img src="media/next-strike.jpg" alt="Next Strike"></a><br><b><a href="https://github.com/mikepapadim/next-strike">Next Strike</a></b><br>Where lightning will strike within the hour, in a storm over Athens<br><sub>TornadoVM, jitNN, Quarkus</sub></td>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/rain-ahead"><img src="media/rain-ahead.jpg" alt="Rain Ahead"></a><br><b><a href="https://github.com/mikepapadim/rain-ahead">Rain Ahead</a></b><br>Eight possible next hours of rain, imagined from the radar<br><sub>TornadoVM, jitNN, Quarkus</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/inferno4j"><img src="media/inferno4j.jpg" alt="Inferno4j"></a><br><b><a href="https://github.com/mikepapadim/inferno4j">Inferno4j</a></b><br>An old-school shooter in which every picture is ray traced<br><sub>TornadoVM, jitNN, Quarkus</sub></td>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/dream-arcade"><img src="media/dream-arcade.jpg" alt="Dream Arcade"></a><br><b><a href="https://github.com/mikepapadim/dream-arcade">Dream Arcade</a></b><br>A brick game without a game: a neural network makes up every frame<br><sub>TornadoVM, jitNN, Quarkus</sub></td>
<td width="33%" valign="top"><a href="https://github.com/kotselidis/what-if"><img src="media/what-if.jpg" alt="What If? The Cookie Island"></a><br><b><a href="https://github.com/kotselidis/what-if">What If? The Cookie Island</a></b><br>Change a rule, and compare two histories of eight million monsters<br><sub>TornadoVM, Apache Iceberg, jitSQL, jitCast, jitLLM, Quarkus</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://github.com/kotselidis/beat-the-machine"><img src="media/beat-the-machine.jpg" alt="Beat the Machine"></a><br><b><a href="https://github.com/kotselidis/beat-the-machine">Beat the Machine</a></b><br>Draw how a line goes on, against four forecasting models<br><sub>TornadoVM, jitCast, Quarkus</sub></td>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/jhive"><img src="media/jhive.jpg" alt="jHive"></a><br><b><a href="https://github.com/mikepapadim/jhive">jHive</a></b><br>A million glowing dots that a whole room moves together<br><sub>TornadoVM, jitNN, jinfer, LangChain4j, Quarkus</sub></td>
<td width="33%" valign="top"><a href="https://github.com/kotselidis/a-brain-in-a-jar"><img src="media/a-brain-in-a-jar.jpg" alt="A Brain in a JAR"></a><br><b><a href="https://github.com/kotselidis/a-brain-in-a-jar">A Brain in a JAR</a></b><br>Every neuron of a fruit fly, and what happens when it tastes sugar<br><sub>TornadoVM, Quarkus</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/learn-to-walk"><img src="media/learn-to-walk.jpg" alt="Learn to Walk"></a><br><b><a href="https://github.com/mikepapadim/learn-to-walk">Learn to Walk</a></b><br>Paint a body out of muscles and watch it learn to walk<br><sub>TornadoVM, jitNN, Quarkus</sub></td>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/living-pictures"><img src="media/living-pictures.jpg" alt="Living Pictures"></a><br><b><a href="https://github.com/mikepapadim/living-pictures">Living Pictures</a></b><br>Creatures that grow from a single cell, and heal when you cut them<br><sub>TornadoVM, jitNN, Quarkus</sub></td>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/darkroom"><img src="media/darkroom.jpg" alt="Darkroom"></a><br><b><a href="https://github.com/mikepapadim/darkroom">Darkroom</a></b><br>Describe a photograph and watch it develop<br><sub>TornadoVM, jitNN, jinfer, LangChain4j, Quarkus</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/cut-me-a-trailer"><img src="media/cut-me-a-trailer.jpg" alt="Cut Me a Trailer"></a><br><b><a href="https://github.com/mikepapadim/cut-me-a-trailer">Cut Me a Trailer</a></b><br>Name a mood, and a real film gets a trailer for it<br><sub>TornadoVM, jitNN, jitLLM, jinfer, LangChain4j, Quarkus</sub></td>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/hologram"><img src="media/hologram.jpg" alt="Hologram"></a><br><b><a href="https://github.com/mikepapadim/hologram">Hologram</a></b><br>Your webcam in 3D, from one ordinary camera<br><sub>TornadoVM, jitNN, Quarkus</sub></td>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/shape-the-wind"><img src="media/shape-the-wind.jpg" alt="Shape the Wind"></a><br><b><a href="https://github.com/mikepapadim/shape-the-wind">Shape the Wind</a></b><br>Draw anything, and let a neural network make it slip through the wind<br><sub>TornadoVM, jitNN, Quarkus</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/doodle-search"><img src="media/doodle-search.jpg" alt="Doodle Search"></a><br><b><a href="https://github.com/mikepapadim/doodle-search">Doodle Search</a></b><br>Your drawing, compared with a million doodles in a millisecond<br><sub>TornadoVM, jitNN, Micronaut</sub></td>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/finish-my-doodle"><img src="media/finish-my-doodle.jpg" alt="Finish My Doodle"></a><br><b><a href="https://github.com/mikepapadim/finish-my-doodle">Finish My Doodle</a></b><br>Draw a circle, say "cat", and get twelve cats<br><sub>TornadoVM, jitNN, Quarkus</sub></td>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/spot-the-flaw"><img src="media/spot-the-flaw.jpg" alt="Spot the Flaw"></a><br><b><a href="https://github.com/mikepapadim/spot-the-flaw">Spot the Flaw</a></b><br>Finds bad parts on a belt after seeing only eight good ones<br><sub>TornadoVM, jitNN, Quarkus</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/any-city"><img src="media/any-city.jpg" alt="Any City"></a><br><b><a href="https://github.com/mikepapadim/any-city">Any City</a></b><br>Name a city and see it rise in light, with sun and shadow<br><sub>TornadoVM, Hardwood, jitNN, jinfer, Quarkus</sub></td>
<td width="33%" valign="top"><a href="https://github.com/kotselidis/manchester"><img src="media/manchester.jpg" alt="Manchester since 1650"></a><br><b><a href="https://github.com/kotselidis/manchester">Manchester since 1650</a></b><br>Drive through the streets of one city, today and in 1889<br><sub>TornadoVM, jitNN, jinfer, Quarkus</sub></td>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/ask-the-city"><img src="media/ask-the-city.jpg" alt="Ask the City"></a><br><b><a href="https://github.com/mikepapadim/ask-the-city">Ask the City</a></b><br>Ask a year of New York taxi trips a question in plain words<br><sub>TornadoVM, jitLLM, LangChain4j, Quarkus</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/talk-of-the-sky"><img src="media/talk-of-the-sky.jpg" alt="Talk of the Sky"></a><br><b><a href="https://github.com/mikepapadim/talk-of-the-sky">Talk of the Sky</a></b><br>What people write on Bluesky right now, as a night sky<br><sub>TornadoVM, jitNN, Quarkus</sub></td>
<td width="33%" valign="top"><a href="https://github.com/kotselidis/big-jar-bang"><img src="media/big-jar-bang.jpg" alt="Big Jar Bang"></a><br><b><a href="https://github.com/kotselidis/big-jar-bang">Big Jar Bang</a></b><br>The first milliseconds of a Java virtual machine, as a universe<br><sub>TornadoVM, jinfer, Quarkus</sub></td>
<td width="33%" valign="top"><a href="https://github.com/kotselidis/baby1948"><img src="media/baby1948.jpg" alt="Baby1948"></a><br><b><a href="https://github.com/kotselidis/baby1948">Baby1948</a></b><br>Program the computer of 1948, then zoom out to a million of them<br><sub>TornadoVM, jinfer, Quarkus</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/watch-it-learn"><img src="media/watch-it-learn.jpg" alt="Watch It Learn"></a><br><b><a href="https://github.com/mikepapadim/watch-it-learn">Watch It Learn</a></b><br>Two neural networks learn a picture by heart while you watch<br><sub>TornadoVM, jitNN, Quarkus</sub></td>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/boundary-battle"><img src="media/boundary-battle.jpg" alt="Boundary Battle"></a><br><b><a href="https://github.com/mikepapadim/boundary-battle">Boundary Battle</a></b><br>Six methods of machine learning colour in your dots<br><sub>TornadoVM, jitNN, Quarkus</sub></td>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/tiny-digits"><img src="media/tiny-digits.jpg" alt="Tiny Digits"></a><br><b><a href="https://github.com/mikepapadim/tiny-digits">Tiny Digits</a></b><br>One short Java method that reads your handwriting<br><sub>TornadoVM, jitNN, Quarkus</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://github.com/kotselidis/six-hops"><img src="media/six-hops.jpg" alt="Six Hops"></a><br><b><a href="https://github.com/kotselidis/six-hops">Six Hops</a></b><br>Ask for something, and fly along the way a vector search takes to find it<br><sub>TornadoVM, JVector, jitNN, Quarkus</sub></td>
<td width="33%" valign="top"><a href="https://github.com/kotselidis/forget-me"><img src="media/forget-me.jpg" alt="Forget Me"></a><br><b><a href="https://github.com/kotselidis/forget-me">Forget Me</a></b><br>Delete yourself from a table, and see what its files still know<br><sub>TornadoVM, Apache Iceberg, Quarkus</sub></td>
<td width="33%" valign="top"><a href="https://github.com/kotselidis/keep-the-lights-on"><img src="media/keep-the-lights-on.jpg" alt="Keep the Lights On"></a><br><b><a href="https://github.com/kotselidis/keep-the-lights-on">Keep the Lights On</a></b><br>Run Britain's power grid for a day, with a forecast that says how sure it is<br><sub>TornadoVM, jitCast, Quarkus</sub></td>
</tr>
</table>

### For developers

<table>
<tr>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/ask-java"><img src="media/ask-java.jpg" alt="Ask Java"></a><br><b><a href="https://github.com/mikepapadim/ask-java">Ask Java</a></b><br>Answers questions about Java, with the JEPs they are based on<br><sub>jitLLM, JVector, LangChain4j, Quarkus</sub></td>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/spring-ai-gpu-on-jvm-jitllm"><img src="media/spring-ai-agents.jpg" alt="Spring AI agents on a GPU"></a><br><b><a href="https://github.com/mikepapadim/spring-ai-gpu-on-jvm-jitllm">Spring AI agents on a GPU</a></b><br>Three agents that examine the JVM, run code and look up JEPs<br><sub>jitLLM, Spring AI</sub></td>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/jitllm-jev-demo"><img src="media/system-one-two.jpg" alt="System One + System Two"></a><br><b><a href="https://github.com/mikepapadim/jitllm-jev-demo">System One + System Two</a></b><br>A help desk that decides first and writes second<br><sub>jitLLM</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/tornadovm-cuda-stack"><img src="media/cuda-stack.jpg" alt="The CUDA stack from Java"></a><br><b><a href="https://github.com/mikepapadim/tornadovm-cuda-stack">The CUDA stack from Java</a></b><br>70,000 images sort themselves, and 20 NVIDIA features are checked<br><sub>TornadoVM, NVIDIA CUDA</sub></td>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/tornadovm-devoxx2026-cuda-demos"><img src="media/cuda-demos.jpg" alt="TornadoVM on NVIDIA CUDA"></a><br><b><a href="https://github.com/mikepapadim/tornadovm-devoxx2026-cuda-demos">TornadoVM on NVIDIA CUDA</a></b><br>23 demos, each next to the same kernel in CUDA C++<br><sub>TornadoVM, NVIDIA CUDA</sub></td>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/tornadovm-mathdx-tile-demo"><img src="media/mathdx-tile.jpg" alt="Java × MathDx Tile"></a><br><b><a href="https://github.com/mikepapadim/tornadovm-mathdx-tile-demo">Java × MathDx Tile</a></b><br>NVIDIA's math libraries inside Java kernels, raced against C++<br><sub>TornadoVM, NVIDIA MathDx</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/tornadovm-tcirviz"><img src="media/tcirviz.jpg" alt="tcirviz"></a><br><b><a href="https://github.com/mikepapadim/tornadovm-tcirviz">tcirviz</a></b><br>Watch a Java kernel become GPU code, stage by stage<br><sub>TornadoVM</sub></td>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/tornadovm-cuda-debugger"><img src="media/cuda-debugger.jpg" alt="TornadoVM CUDA debugger"></a><br><b><a href="https://github.com/mikepapadim/tornadovm-cuda-debugger">TornadoVM CUDA debugger</a></b><br>Stop inside a running kernel and look at a single GPU thread<br><sub>TornadoVM, NVIDIA CUDA</sub></td>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/tornadovm-bytecode-analyzer"><img src="media/bytecode-analyzer.jpg" alt="TornadoVM Bytecode Analyzer"></a><br><b><a href="https://github.com/mikepapadim/tornadovm-bytecode-analyzer">TornadoVM Bytecode Analyzer</a></b><br>See how data moves between tasks<br><sub>TornadoVM</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/TornadoVMPulse"><img src="media/pulse.jpg" alt="TornadoVMPulse"></a><br><b><a href="https://github.com/mikepapadim/TornadoVMPulse">TornadoVMPulse</a></b><br>The profiler's log as charts of time, copies, memory and power<br><sub>TornadoVM</sub></td>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/kernel_analyzer_tornadovm"><img src="media/kernel-analyzer.jpg" alt="Kernel Static Analyzer"></a><br><b><a href="https://github.com/mikepapadim/kernel_analyzer_tornadovm">Kernel Static Analyzer</a></b><br>What may slow down an OpenCL kernel, without running it<br><sub>OpenCL</sub></td>
<td width="33%" valign="top"><a href="https://github.com/mikepapadim/demoDevoxx"><img src="media/devoxx-belgium.jpg" alt="Devoxx Belgium 2026"></a><br><b><a href="https://github.com/mikepapadim/demoDevoxx">Devoxx Belgium 2026</a></b><br>The demos of the talk, one script for each part<br><sub>TornadoVM, jitLLM, NVIDIA CUDA</sub></td>
</tr>
</table>

## Contents

- [All demos at a glance](#all-demos-at-a-glance)
  - [For developers](#for-developers)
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

**[Manchester since 1650](https://github.com/kotselidis/manchester)**<br>
A film and a drive through 370 years of one city. It rises from old maps and laser measurements, and a narrator tells of its people, from the Romans to graphene. Go down into the streets, drive around, and look through a lens into another time. The walls are drawn, and the demo says what is mapped, measured or a guess.

```bash
jbang manchester@kotselidis/manchester
```

<sub>**Mac** · about 240 MB at the first start · TornadoVM, jitNN, jinfer, Quarkus</sub>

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

**[Baby1948](https://github.com/kotselidis/baby1948)**<br>
The Manchester Baby of 1948 was the first computer that ran a program from its own memory: 32 lines with 32 bits, on a round green screen. Write your own program for it, with a tutorial and a narrator. Then zoom out to a million of them, all running on your GPU, and let them show your webcam.

```bash
jbang baby1948@kotselidis/baby1948
```

<sub>**Mac** · 164 MB for the narrator · TornadoVM, jinfer, Quarkus</sub>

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

**[Tiny Digits](https://github.com/mikepapadim/tiny-digits)**<br>
Draw a digit, and one Java method of 356 bytes reads it. All that it has learned is a text of 90 letters inside the method, and it reads 94% of the MNIST test digits right. Point at a letter to see what it looks at, or let the GPU find a new text: 4,096 random ones learn to read while you watch.

```bash
jbang tiny@mikepapadim/tiny-digits
```

<sub>**Linux + NVIDIA** · 11 MB for the first search · TornadoVM, jitNN, Quarkus</sub>

**[Six Hops](https://github.com/kotselidis/six-hops)**<br>
A vector search looks at almost nothing, and here you see how. 224,482 Wikipedia articles link themselves into a graph while you watch. Then type a sentence, and fly from article to article along the way that the search takes. Start at any star, and switch the work between the CPU and the GPU.

```bash
jbang hops@kotselidis/six-hops
```

<sub>**Mac** · 746 MB at the first start · TornadoVM, JVector, jitNN, Quarkus</sub>

**[Forget Me](https://github.com/kotselidis/forget-me)**<br>
A delete in a data lake deletes nothing. Write your name into an Apache Iceberg table with 16.8 million orders, delete yourself, and let the GPU read every byte on the disk: your name is still there. Then erase it step by step, until nothing is left.

```bash
jbang forget@kotselidis/forget-me
```

<sub>**Mac** · no data to download, 3 GB of free disk space · TornadoVM, Apache Iceberg, Quarkus</sub>

**[Keep the Lights On](https://github.com/kotselidis/keep-the-lights-on)**<br>
Read tomorrow's forecast, choose how many power stations to start, and then a real day of 2026 plays out. The forecast follows while you change the wind, the sun and the temperature. Start too few stations, and parts of Britain go dark on the map.

```bash
jbang lights@kotselidis/keep-the-lights-on
```

<sub>**Mac** · 330 MB at the first start · TornadoVM, jitCast, Quarkus</sub>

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

## Demos without an installation

- **[demo-to-go](https://github.com/kotselidis/demo-to-go)** - Turns a TornadoVM demo with a web page into a site that runs in the browser alone. Visitors need no server, no Java and no installation: the kernels run on their graphics card through WebGPU, and the rest of the Java runs as JavaScript. Not every demo can go. The tool first says what stands in the way, and the finished page tells visitors what is different. To see a result, open [Baby1948 in the browser](https://kotselidis.net/baby1948-web/). You need a browser with WebGPU, such as a current Chrome.

## Contributing

Built something with one of these projects? Open a pull request that adds it to the section that fits. Say in two or three sentences what people see and what they can do, then where you tested it, what it downloads, and which projects it uses. If it has a page to look at, add a tile too: a picture of 640 × 360 in `media/`.

## License

This list is under the [Apache License 2.0](LICENSE). Each demo has its own license; see its repository. The picture of Baby1948 contains a [photo of the replica in Manchester](https://commons.wikimedia.org/wiki/File:SSEM_Manchester_museum_close_up.jpg) by Parrot of Doom, changed, and is under [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/). The picture of Manchester since 1650 uses maps © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), a map of 1888–89 by the Ordnance Survey, reproduced with the permission of the [National Library of Scotland](https://maps.nls.uk/) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), changed), and heights © Environment Agency ([Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/)); [all sources](https://github.com/kotselidis/manchester#data) are in its repository.
