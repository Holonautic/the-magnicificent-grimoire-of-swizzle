+++
title = "a tale of TYPES and TURTLES"
description = "adding a new automaton to <cite>Shaderland</cite>, and meeting some esoteric programming features on the way"
date = 2026-11-19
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

Most shader node editors also support multiple vector types. In Blender for example, data types are represented by colours, and the structure of the data being manipualted is represented by shapes. So a single floating-point number that varies per element (e.g. per vertex in a mesh) is represented by a grey diamond; a constant vector type is a blue rectangle, a socket which supports multiple structures is a circle, and so on. Blender 5.2.3 has at least 14 data types.

{{<image path="img/blender_nodes.png" alt="An example of some Blender nodes showing a few of the different types." /> }}

Shaderland isn't going to go quite that far! But we certainly need at least vec3s.

Making this work was a little involved. Generating the main shader code wasn't so hard, since WGSL supports type inference, so emitting statements like `let node_13 = //some function` would work just fine whether that function returns a scalar or a vector. However, the nodes must also emit another shader which previews the output of each node, and a CPU-side evaluation path used for evaluating the automaton, and that's more complex.

When all nodes emit the same data type, it is easy to store the output of each node in an array which can be indexed later on in the calculation. But now nodes can emit and read different sizes of data. I considered a few possibilities here...

### take advantage of naga's [intermediate representation](https://docs.rs/naga/latest/naga/ir/index.html)?

[Naga](https://docs.rs/naga/latest/naga/index.html) is WGPU's shader compiler, which compiles languages like WGSL and GLSL into representations like SPIR-V which can be sent to the graphics card. There's a whole convoluted chain of compilation here, because once the SPIR-V gets to the graphics card it will get *further* compiled into the actual ISA by the driver.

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

## ok, we're implementing vector types

So! We "just" need to alter the shader functions to have typed outputs, to alter the codegen to handle types, to alter the CPU evaluator to both store and lookup the node outputs in the right places, and other fun things like that.

The first step got three different output colour channels working, supporting three different colours of Swizzle which each respond to a different channel. Other nodes could only, at this point, send and receive f32s.

(video)

But it seems like a good time to get the whole thing in. We'll need full support for types, and it will be easier to design the puzzle progression once that's fully working already.

I won't describe all of Shaderland's internal wiring in detail, but I did want to illustrate one case since it leads to some interesting corners of programming language design.

### what if we had variadic generics

Mostly, this amounted to duplicating code. Do everything for all the f32 inputs, and do it again for the vec3 inputs.

Any time a programmer has to copy paste something, she will start to speculate about language features that would make it easier. Like what if you could have a varying number of generic parameters? Like what if you could specialise into
```rust
let n1: Node<(f32)>;
let n2: Node<(f32, Vec3)>;
let n3: Node<(f32, Vec3, Vec4)>;
```
from one piece of generic code and I wouldn't have to duplicate a bunch of code (with error-prone copy pasting) every time I want to add a new type to the compiler?

This actually has a name: it's called "variadic generics" and it's been proposed [a few times](https://github.com/rust-lang/lang-team/blob/main/src/design_notes/variadic_generics.md), [for example](https://gist.github.com/soqb/9ce3d4502cc16957b80c388c390baafc). Actually it turns out that there was very recently [a survey](https://blog.rust-lang.org/inside-rust/2026/10/27/variadic-generics-micro-survey-results/) on this very subject. The result was mostly 'this would be neat', so maybe Rust will have that in the future. Right now, though, it doesn't.

So we have to try something else...

### more and more data

In any case, the function emitted by each node has so far been represented by an enum, and here I mean the classic C-like kind which is just a fancy integer. Something like this...

```rust
#[repr(usize)]
pub enum ShaderFunction {
    Add,
    Multiply,
    Divide,
    Subtract,
    Step,
    Modulo,
    Abs,
    Sqrt,
    Sin,
    Atan2,
    InputX,
    InputY,
    InputT,
    Output,
    LineStep,
    Cube,
}
```

Adding more types ended up amounting to splitting the `ShaderFunction` enum into variants that contain other enums like `ShaderFunction::F32(ShaderFunctionF32)`, based on output type. I considered further splitting it to also have variants for input type but ended up that would add unnecessary complexity.

Now, instead of having 0-4 arguments, nodes can have 0-4 f32 arguments and 0-4 vec3 arguments. All these arguments are stored in fixed-size ArrayVecs allocated inside the `Node` itself (which is ultimately stored on the heap inside the [petgraph](https://docs.rs/petgraph/latest/petgraph/index.html) DAG). This has the drawback that the amount of space taken up by a node will grow as I add more types: it needs space for four f32s, four vec3s and so on.

This could become a problem at some point if I end up wanting loads more types? At the moment a node is 168 bytes, with 104 of those bytes going to storing the field values. Since we spend a lot of time iterating over nodes, this could affect cache efficency. But right now this is far from a performance bottleneck, so we'll cross that bridge later if necessary (e.g. switching to a struct-of-arrays representation?).

Right now, no nodes actually *use* all four of either input type, but we might want more complex nodes in the future, for example a node that creates a diagonal line with a particular slope and intercept. Ideally, I would like the player to be able to create their own node groups, though it remains to be determined how that will interact with puzzle designs that restrict the available nodes.

### macros... rule?

As a result of this, we are ending up with a lot of `thing_f32` and `thing_vec3` code in functions which evaluate nodes, emit shader code, etc. Nodes are now carrying around `NodeFields` with a `.f32` field, a `.vec3` field and so on. And there's some new bits and pieces going around, like a `Type` enum which (you'll never guess) represents different types, and a cousin `Value` enum whose variants can wrap `f32`s and `vec3`s, and...

Honestly it is starting to feel unpleasantly messy and the risk of bugs feels high, and we're only on two types still. Is writing a compiler just like this?

Anyway, there are a couple of ways to solve this code duplication.

One is to write a little generic function inside the larger function. An example, from the code path that evaluates the shader on the CPU while inspecting a certain pixel:
```rust
fn fetch_args<T>(fields: impl Iterator<Item = Field<T>>, ty: Type)
    -> Result<ArrayVec<[T; 4]>, Error> {
    fields.enumerate()
        .map(|(field_index, field)| 
            /* do some stuff that's the same for each type */
        )
        .collect()
}
```
Did you know that if you `collect` an iterator of `Result<T>`s into a `Result<Collection<T>>`, it just automatically does what you'd want it to do, i.e. give `Err` on the first `Err` and `Ok` if they're all `Ok`? Sometimes Rust is like, *too* nice.

Once you've defined this function, you can call it like this:
```rust
fetch_args(node.fields.f32.iter(), Type::F32)
```
Rust will infer the type of `T` is `f32`, though you still have to supply the `Type` enum. (There is a solution to this...)

However this doesn't always get you there; sometimes you need to copy the *shape* of the code but there are places where the code depends on specialisation in a way that isn't so easily expressed by the type system.

In this case, a previous node's output at a certain position is stored in a `Value` enum on that node, which might be a variant like `Vec3(vec3)` or `F32(f32)`, and I want to unwrap it appropriately (and produce an `Err` if it's the wrong type, because this indicates a bug in the compiler). In the duplicated code this just looked like...
```rust
match value {
    Some(Value::F32(val)) => Ok(val),
    None => Err(InputError::Missing)
    _ => Err(InputError::Type),
}
//...
match value {
    Some(Value::Vec3(val)) => Ok(val),
    None => Err(InputError::Missing),
    _ => Err(InputError::Type),
}
```
At first, I couldn't think of a good way to specialise like this in a generic function, because match statements must return a consistent type. If you try to be clever and write something like this...
```rust
match (ty, value) {
    Some((Type::F32, Value::F32(val))) => Ok(val),//Result<f32>
    Some((Type::Vec3, Value::Vec3(val))) => Ok(val),//Result<Vec3>
    None => Err(InputError::Missing)
    _ => Err(InputError::Type)
}
```
...it gives a type error, for obvious reasons that nevertheless only became 'obvious' after I'd written it and gotten a compile error ;p

Another point of friction is that generic functions can't close over their scope, so you have to feed in lots of additional references. For example, in one function, I need to collate the inputs to a node, either from the constant 'literal' values or from a previous node. The function signature for this operation needs to be something like
```rust
fn fetch_args<T>(
    fields: impl Iterator<Item = Field<T>>,
    edges_in: Edges,
    graph: &StableGraph<Node, Edge>
)
```
and it's all pretty noisy.

What about macros? I'm not quite so familiar with Rust macros, so this was a nice opportunity to get better at them. Unlike functions, macros take 'meta-variables' which have types like `expr`, `literal` or `path`. After some trial and error I found I mostly wanted to feed them `expr` (for 'use this field of this struct') and 'path' (for 'use this enum variant').

We can write a macro along these lines...
```rust
macro_rules! fetch_args {
    ($fields: expr,$ty: path,$value: path)
 => {
    $fields.enumerate()
        .map(|(field_index, field)| {
            /* do some stuff that's essentially the same for each type */
        })
        .collect::<Result<ArrayVec<[_;4]>>,Error>()
 }
```
and now 'calling' it looks pretty similar to the generic function, except we also need to supply the variant of `Value` to use:
```rust
fetch_args!(node.fields.f32, Type::F32, Value::F32)
```
and the troublesome match statement looks like...
```rust
Some($value(value)) => Ok(value),
None => Err(InputError::Missing),
_ => Err(InputError::Input)
```
This works because the two different macro expansions end up having different types. Macro expansion precedes the type system, so in this instance it ends up effectively a lot closer to duck typing: if you give it an invalid combination of types it will cause an error somewhere *inside* the macro code, rather than immediately spotting it at the call site.

### but actually generics save the day?

However, something still feels off about this. Why do we need to type out f32 three times every time we use this pattern? Must we really abandon the type system? What if there *was* a way to abstract out this repetition?

After some more thought, I realised I could make all this introspection stuff work using generics. Ultimately the `Type` and `Value` enums are just glue; really, it would be nice if we could use the actual `f32` and `Vec3` types directly (in a way that can easily be extended once other types get added). That ends up looking like this...

```rust
pub trait ShaderType {
    const TYPE: Type;
}

impl ShaderType for f32 {
    const TYPE: Type = Type::F32;
}
//etc.

pub trait UnwrapValue<T> {
    fn unwrap(self) -> Result<T, InputError>;
}

impl UnwrapValue<f32> for Value {
    fn unwrap(self) -> Result<f32, InputError> {
        match self {
            Value::F32(val) => Ok(val),
            _ => Err(InputError::Type)
        }
    }
}
```

Generic traits can also be used to map from types to repeated code. For example, a common need is iterating over the appropriate array in a struct of arrays of different types, and that can be done by implementing a trait multiple times for a type with different type arguments...
```rust
pub struct NodeFields {
    pub f32: ArrayVec<[Field<f32>; MAX_FIELDS]>,
    pub vec3: ArrayVec<[Field<Vec3A>; MAX_FIELDS]>,
}

pub trait FieldIterator<'a, T: 'a> {
    fn iter(&'a self) -> impl Iterator<Item = &'a Field<T>>;
}

impl<'a> FieldIterator<'a, f32> for NodeFields {
    fn iter(&'a self) -> impl Iterator<Item = &'a Field<f32>> {
        self.f32.iter()
    }
}
//etc.
```
If we only had to do operations like 'iterate over each array in the `NodeFields` struct' in one place, this would be entirely pointless, but now it's doing some DRY work throughout the codebase.

With these weapons in hand, implementing the generic function becomes possible! Now the signature ends up looking like...

```rust
fn fetch_args<'a, T: 'a + ShaderType + Default + Copy>(
    fields: &'a impl FieldIterator<'a, T>,
    //and also all the other stuff in the scope it needs
) -> Result<ArrayVec<[T; 4]>, InputError>
where
    elements::Value: UnwrapValue<T>,
{/*... do some stuff... */}
```
and the troublesome match statement can be reduced to
```rust
value.ok_or(InputError::Missing).and_then(Value::unwrap)
```
and the call site is just
```rust
fetch_args::<f32>(self.fields, //whatever other stuff)
```
...which makes all the assumptions a lot more explicit at least. Is this 'more Rusty'? I'll be real, at this point I do not know. But it ought to compile out pretty much the same after LLVM's had its fun with inlining everything.

But this still feels like it could be better! After *this* refactor I realised that pretty much all these generic functions end up working the same way: take the fields of the relevant type `T`, iterate them and map some closure that's built inside the generic function but generally maps `Thing<T>` to `OtherThing<T>`, then collect them; after doing that for each type on `NodeFields` it's time to feed all those little groups into some other function.

For example, once we've constructed `arguments_f32` and `arguments_vec3` using the generic `fetch_args` for each type, we can feed them into `evaluate_node(arguments_f32, arguments_vec3, position, time)`.

Well, really, it would be nice if the `NodeFields` could be generic, along the lines of...

```rust
pub struct NodeFields<Collection> {
    pub f32: Collection<f32>,
    pub vec3: Collection<Vec3>,
}
```
and then create some kind of 'generic map' where each thing gets mapped with the appropriate specialisation of the generic function. But that is what's known as a [higher-kinded type](https://en.wikipedia.org/wiki/Kind_(type_theory)), and Rust doesn't have those. (Not without some [mindbending hackery](https://hugopeters.me/posts/14/) anyway).

I think that's enough mucking about for now. A more elegant design likely awaits somewhere.

## visuals for vector-typed nodes

With nodes now supporting vector types, we need to visually distinguish between links that are vector-typed and links that are float-typed. We also need to add UI states to indicate which type of link is being created, and forbid linking an output to the wrong type of input.

### node symbols

The first step was to create some nodes which represent vector operations. There are various nodes which are just component-wise versions of the standard float nodes. To represent these, I'm trying a visual language of duplicating the original icon three times for a vector node. (Arguably it's not necessary to have different icons---in shader coding, we don't typically make any syntactic distinction between `vec + vec` and `float + float`---but I would like the type differences to be as visually unmistakeable as possible.)

More complex is how to represent dot and cross products, some of the most fundamental vector operations. They're named after the usual notations used: $\mathbf{u}\cdot\mathbf{v}$ is the [dot product](https://en.wikipedia.org/wiki/Dot_product) and $\mathbf{u}\times\mathbf{v}$ is the [cross product](https://en.wikipedia.org/wiki/Cross_product). Both of them have elegant geometric interpretations, but it's hard to show at a glance what they do.

The nodes in Shaderland so far fall into two groups: either they just show the standard maths symbol ($+$,$\times$,$\sqrt{\thinspace}$ etc.) or they are a small plot of the function. A few have a little diagram, like `atan` showing the angle between two lines.

With the cross product, the illustration could show that they make a perpendicular vector. For the dot product, there isn't really such a great visual for 'a scalar representing how parallel two vectors are'. However, dot products correspond to projection, so I tried to illustrate the projection of one vector against another vector. This isn't exactly the dot product, which scales with the length of both vectors, but hopefully close enough to communicate the gist.

Here are the new node symbols, first iteration...

{{<image path="img/new_vector_nodes.png" alt="The ten new nodes for handling vectors in Shaderland." /> }}

Hopefully these are all self-explanatory once you're familiar with the scalar versions of those nodes. The one I'm least sure about is the dot product; if you squint, you can kind of make out what the diagram is showing, but really it looks more like a piece of [Russian constructivism](https://en.wikipedia.org/wiki/Beat_the_Whites_with_the_Red_Wedge). Perhaps with some more iteration on the colours it will be clearer. Anyway...

### even more ribbon cables!

Next up is altering the shader that draws links between nodes to support a parallel shift and create a ribbon-cable like representation for vector-valued links. The links between nodes in Shaderland are simply Bézier curves with the handles scaled based on the distance between the nodes. It doesn't really look great when the input is to the right of the output but otherwise works quite well.

The actual links between nodes are made by instancing lots of procedurally generated cylinders, so I can slide vertices in the direction of the curves [Frenet-Serret normal](https://en.wikipedia.org/wiki/Frenet%E2%80%93Serret_formulas) to make a ribbon.
