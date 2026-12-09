+++
title = "a tale of TYPES and TURTLES"
description = "adding a new automaton to <cite>Shaderland</cite>, and meeting some esoteric programming features on the way"
date = 2026-12-04 00:00:00
+++
Welcome back: this is the second devlog of <cite>Shaderland</cite>, my graphics programming puzzle game. The [first part of this series](1-init) introduced the overall concept of the game and the story so far. So what's next?

Well, the puzzles in the demo are all quite introductory. I would like to give you a sense of where the game *can* go, with a full suite of nodes and mechanics.

The first such mechanic is a new automaton: the turtle, whose purpose is to introduce the subject of colour channels.

<toc />

## turtles

As an automaton, Swizzle responds to just brightness from black to white, and the shaders you create in the node editor are similarly single-valued (greyscale). But this is an artificial limit; fragment shaders generally set all four RGBA channels at once. (In a deferred pipeline, they'll write a lot more than that to a 'G-buffer'.)

For Swizzle, white pixels are solid and dark pixels are air. This is captured in a short list of automaton rules for different patterns of $3&times;3$ groups of pixels. The rules say things like like 'if swizzle is on a black pixel, and there is a white pixel below, a white pixel ahead and below, and a black pixel ahead, swizzle moves one pixel to the right'. (Basically it's a big old list of patterns in a match statement.)

For the turtle, the behaviour will be different. Instead of reading one number per pixel, the turtle reads *two* numbers: the red and blue colour channels. Red determines how far the turtle moves left and right, while blue determines how far the turtle moves up and down. This opens a whole new class of puzzles where you need to think about multiple colour channels in tandem.

### logo

The choice of animal is inspired by the [Logo](https://en.wikipedia.org/wiki/Logo_(programming_language)) programming language. As far as I remember, this was the very first programming language I learned as a kid. In Logo, you direct a turtle with commands like 'go forward' and 'rotate left'. As it moves, the turtle draws a line, allowing it to create [complex geometric figures](https://en.wikipedia.org/wiki/Turtle_graphics) similar to what can be drawn on a pen plotter.

What was not so apparent to me at that age was that Logo is actually a dialect of Lisp! Fancy that, doing ~functional programming~ from the very beginning...

Like the turtle in Logo, the turtle of Shaderland is directed to go in different directions. However, it doesn't really have a concept of 'facing direction'. A red pixel next to a black pixel could easily leave the turtle wiggling on the spot. To mitigate this, I may need to take the average colour of a group of pixels, allowing the turtle to turn more smoothly.

## modelling a turtle

Swizzle is very cute. Can a turtle be equally cute?

Early design iterations ended up looking more like a bug than a turtle. Gradually, with some reference to the actual animal, it got refined.

{{<image path="/img/turtles.webp" alt="A series of 12 design iterations of the Shaderland turtle character, experimenting with arrangements of triangles on its shell." />}}

The turtle's head quickly became the RGB 'hello triangle' which is no doubt familiar to anyone who's tried writing a renderer. The body took a lot more iteration, but eventually landed on something that does have the feeling of a turtle's shell...

{{<image path="/img/final-turtle.webp" alt="The final design of the turtle, with a green shell made of triangle strips." />}}

The design language for Shaderland's creatures is triangles separated by small gaps. Turtle shells in nature, however, tend to have polygonal sections with a lot more sides (resembling somewhat a Voronoi diagram). But these two triangle strips reasonably give the *suggestion* of a turtle shell, since the [triangular tiling](https://en.wikipedia.org/wiki/Triangular_tiling) is closely related to the [hexagonal tiling](https://en.wikipedia.org/wiki/Hexagonal_tiling).

The turtle is rigged in a similar manner to Swizzle, with bones controlling each limb so it can wiggle its legs.

## adding colour to the simulation

Before we get to the turtle, we need to introduce the concept of colour channels. This can be done with Swizzle, just by making multiple Swizzles that each respond to a different colour channel.

*That* in turn requires setting up the output node to receive multiple colour inputs, and then setting up the two parallel codegen paths to handle this case. And more generally, this is a good time to introduce vector types to the node editor.

Shader code involves, generally speaking, a lot of vector manipulation. There are a few reasons for this. The main one is just that that's just the sort of maths we need to do in graphics, since we're usually transforming points in spaces. It also has to do with vectorisation in the computing sense, performing SIMD instructions in vector registers. So, we wouldn't really be learning much about graphics without doing any vector calculations. 

Most shader node editors also support multiple vector types. In Blender for example, data types are represented by colours, and the structure of the data being manipulated is represented by shapes. So a single floating-point number that varies per element (e.g. per vertex in a mesh) is represented by a grey diamond; a constant vector type is a blue rectangle, a socket which supports multiple structures is a circle, and so on. Blender 5.2.3 has at least 14 data types.

{{<image path="img/blender_nodes.png" alt="An example of some Blender nodes showing a few of the different types." /> }}

Shaderland isn't going to go quite that far! But we certainly need at least `vec3`s.

Making this work was a little involved. Generating the main shader code wasn't so hard, since WGSL supports type inference, so emitting statements like `let node_13 = //some function` would work just fine whether that function returns a scalar or a vector. However, the nodes must also emit another shader which previews the output of each node, and a CPU-side evaluation path used for evaluating the automaton, and that's more complex.

When all nodes emit the same data type, it is easy to store the output of each node in an array which can be indexed later on in the calculation. But now nodes can emit and read different sizes of data. I considered a few possibilities here...

### take advantage of naga's [intermediate representation](https://docs.rs/naga/latest/naga/ir/index.html)?

[Naga](https://docs.rs/naga/latest/naga/index.html) is WGPU's shader compiler, which compiles languages like WGSL and GLSL into representations like SPIR-V which can be sent to the driver through the Vulkan API. There's a whole convoluted chain of compilation here, because once the SPIR-V gets to the graphics card driver, it will get *further* compiled into the actual chip's ISA. The whole chain is something like this...

$$\text{node graph} \xrightarrow{\text{Shaderland}} \text{WGSL} \xrightarrow{\text{Naga}} \text{SPIR-V} \xrightarrow{\text{driver's Vulkan implementation}} \text{GPU instructions}$$

But anyway. Every time you change the structure of the graph in Shaderland, it recompiles the whole shader with Naga to create a module in Naga's IR.

If the Naga output could be evaluated on the CPU, everything would be golden: I would be almost guaranteed there would never be a discrepancy between CPU and GPU because it would all be the same code. But sadly there is no Naga backend for CPU.

I considered...

- the [Naga-Rust](https://github.com/kpreid/naga-rust/) project which lets Rust be a Naga backend for compile-time testing. This is a cool project, but I can't reasonably ship the Rust compiler along with Shaderland.
- writing my own Naga evaluator from the IR. but the IR is way more complex than what Shaderland needs, so this seemed like a huge yakshave.
- as far as I can find, nobody's made a CPU-side SPIR-V evaluator that I could easily link either!

### evaluate the automaton pixels on the GPU?

OK, so not Naga. What about evaluating the pixels which are fed into the automaton on the GPU?

In earlier builds, this is actually how Shaderland worked. However, because of the way Iced is designed, I had to build a parallel GPU state to compile everything twice; also the fact that the GPU must be asynchronously read back added a complicated overhead. Once I moved to evaluating on the CPU, I was able to add some extra features like an 'inspector' showing the value produced for a given pixel at each node. It would not be ideal to have to do a GPU round-trip for every operation like this.

I also considered a design where multiple steps of the automaton might be evaluated at once on the GPU, or even moving the entire automaton and simulation code into a compute shader and only reading back whether the player had won. However, this would still be a problem for those other features.

Maybe, if I move off Iced, it would be possible to do all the relevant GPU operations at once and get the result back in time for each frame; for now though I really don't want to be doing GPU readbacks all the time so let's try something else.

### use existing compiler infrastructure?

Shaderland is a game whose core mechanic is a compiler. Reinventing wheels is generally considered unwise. Maybe I could take a leaf out of [Septabee](https://septabee.nekoweb.org/)'s book and emit LLVM IR... yeah, no, that is *way* more complicated than what I'm doing. As much fun as it would be to learn how to make a compiler backed by LLVM, the added complexity would only be useful if evaluating a handful of pixels was really a performance bottleneck and... probably not.

## ok, we're implementing vector types (a type system adventure)

So! We "just" need to alter the shader functions to have typed outputs, to alter the codegen to handle types, to alter the CPU evaluator to both store and lookup the node outputs in the right places, and other fun things like that.

The first step got three different output colour channels working, supporting three different colours of Swizzle which each respond to a different channel. Other nodes could only, at this point, send and receive single floating-point numbers.

{{<localvideo path="/video/shaderland-demo-merged-v2.mp4" alt="a demo of solving a level using three different output colours." />}}

But it seems like a good time to get the whole thing in. We'll need full support for types, and it will be easier to design the puzzle progression once that's fully working already.

Implementing this led to some interesting corners of Rust present and future. Without variadic generics, what can we do to avoid code repetition and make our design intent clear to the compiler? This ended up being such a big tangent I've moved it all to a [separate article](../2-1-variadic/).

## visuals for vector-typed nodes

With nodes now supporting vector types, we need to visually distinguish between links that are vector-typed and links that are float-typed. We also need to add UI states to indicate which type of link is being created, and forbid linking an output to the wrong type of input.

### node symbols

The first step was to create some nodes which represent vector operations. There are various nodes which are just component-wise versions of the standard float nodes. To represent these, I'm trying a visual language of duplicating the original icon three times for a vector node. (Arguably it's not necessary to have different icons---in shader coding, we don't typically make any syntactic distinction between `vec + vec` and `float + float`---but I would like the type differences to be as visually unmistakeable as possible.)

More complex is how to represent dot and cross products, some of the most fundamental vector operations. They're named after the usual notations used: $\mathbf{u}\cdot\mathbf{v}$ is the [dot product](https://en.wikipedia.org/wiki/Dot_product) and $\mathbf{u}\times\mathbf{v}$ is the [cross product](https://en.wikipedia.org/wiki/Cross_product). Both of them have elegant geometric interpretations, but it's hard to show at a glance what they do.

The node icons in Shaderland so far fall into two groups: either they just show the standard maths symbol ($+$,$\times$,$\sqrt{\thinspace}$ etc.) or they are a small plot of the function. A few have a little diagram, like `atan` showing the angle between two lines.

With the cross product, the illustration could show that they make a perpendicular vector. For the dot product, there isn't really such a great visual for 'a scalar representing how parallel two vectors are'. However, dot products correspond to projection, so I tried to illustrate the projection of one vector against another vector. This isn't exactly the dot product, which scales with the length of both vectors, but hopefully close enough to communicate the gist.

Here are the new node symbols...

{{<image path="img/new_vector_nodes.png" alt="The ten new nodes for handling vectors in Shaderland." /> }}

Hopefully these are for the most part self-explanatory once you're familiar with the scalar versions of those nodes.

The one I'm least sure about is the dot product (top left); if you squint, you can kind of make out what the diagram is showing, but really it looks more like a piece of [Russian constructivism](https://en.wikipedia.org/wiki/Beat_the_Whites_with_the_Red_Wedge). Perhaps with some more iteration on the colours it will be clearer. Anyway...

### node interaction widgets

If nodes can store vectors, how do we depict them? It took a while to iterate on the widget design and getting it all to work well. While I was here, I also wanted to improve the look and feel of numerical inputs in general, since that's been a persistent point of confusion for players.

First, the scalar numerical inputs. They now display a horizontal ruler when hovered, which moves with the mouse to show the amount the value has been adjusted. There's also a ratchet-clicking sound courtesy of Yuri Heart, who is currently working hard on expanding the soundtrack! I believe with this it will be immediately clear how the control works.

{{<localvideo path="/video/scalar-input.mp4" alt="A demonstration of adjusting scalar-valued inputs."/>}}

Second, the vector-valued inputs. This needed something a bit more complex. Showing all the components for every input would be very cluttered, and I wanted a simple visual representation to show the rough size and sign of the three vector components. When hovering, three numerical inputs appear to adjust each control. The line length is based on the `tanh` of the length, so for very large components it saturates and doesn't cover the whole screen.

{{<localvideo path="/video/vector-input.mp4" alt="A demonstration of adjusting vector-valued inputs."/>}}

The three lines resemble the axes of a 3D space, and each line connects to its corresponding numerical input in a way that is *hopefully* intuitive (with colour tints to help reinforce the assocation of x and red, y and green, and z and blue). I'm not 100% that the arrangement of the values in the vector, which has z at the top and x at the bottom when the values are positive, will be intuitive. Hopefully, though, players will discover how these widgets work by fiddling with them.

### even more ribbon cables!

Next up is drawing a ribbon-cable like representation for vector-valued links between nodes. These links Shaderland are simply Bézier curves, with the handles scaled based on the distance between the nodes. It doesn't really look great when the input is to the right of the output, but otherwise works quite well.

The actual links between nodes are made by instancing lots of procedurally generated cylinders, so I can slide vertices in the direction of the curve's [Frenet-Serret normal](https://en.wikipedia.org/wiki/Frenet%E2%80%93Serret_formulas) to make a ribbon.

{{<image path="img/ribbons.png" alt="An example of a node graph made with the new vector-typed links." />}}

(Incidentally, these curves are drawn by instancing a bunch of cylinders. The CPU produces a buffer of instances with start and endpoints and directions at the sampled point on the curve, and the vertex shader procedurally generates a triangle strip for each instance.)

## the turtle moves

With all this set up, it became possible to implement the turtle. One demo of how it works is to create a circular or spiral motion, using a vector cross product...

{{<localvideo path="/video/turtle-swim.mp4" alt="The turtle swims around an arrangement of concentric rings designed to make it swim in circles."/>}}

...which also coincidentally makes turtle solutions resemble a nice little bi pride flag. (Perhaps we should see what motions the other pride flags give...)

The turtle's animation is all based on its speed. When it is moving slowly, it also wiggles its fins slowly. It has slightly fewer bones than Swizzle, meaning the bone buffer had to be padded a bit, but the vertex shader (which performs standard linear blend skinning) could work just the same.

After fixing various 'wrong buffer' bugs which caused weird explosions of triangles, it was very satisfying to finally see the turtle swim in a circle, and start experimenting with different ways to steer it.

The turtle calculates an average over a small patch of pixels, and its velocity is smoothed, so it will turn at least somewhat gracefully when crossing over a step change in the shader. The head turns more quickly, which gives it a bit of extra life. I plan to extend the animations so that the left and right fins can move at different speeds.

Along with support for the turtle, it is now possible to have arbitrary numbers of characters in a level. This was the main barrier in the way of implementing later puzzles with different types of Swizzle and goals/obstacles for each one.

## what is next for Shaderland?

Time has really flown by (not helped by mental health struggles, unfortunately.) The planned Early Access release date is rapidly approaching.

The next thing to implement is to finish building the level editor, which I will use to develop the remaining puzzles... and also give you to make your own Shaderland puzzles. (Alongside this, a sandbox for artistic purposes.)

There is now a [fan discord](https://discord.gg/trfuXjTw6v) where you can follow development more granularly and give me feedback on the game. Big thanks to those who've already given their thoughts!

I've addressed some of the issues that have arisen, including applying the sRGB OETF to the visual outputs of your shaders in order to make gradients perceptually uniform rather than linear. This makes it a lot easier to tell where the midpoint of a gradient is, and hopefully is less confusing. I intend to make this toggleable, as well as adding some other filtering options, e.g. an edge-detection filter.

I have also been working on developing the narrative of Shaderland, both the content of it and how it's presented. I hope you will enjoy the story of who Lilith was, and the shady CCRU-esque occult organisation that you and she fell into. I hope to soon bring these various strands together and update the demo, and not long after that, reach the Early Access release.

The next blog post will concern narrative and puzzle design! And of course, [read on](../2-1-variadic/) if you would like to learn about some Rust type system shenanigans.
