This page discusses a few interesting features of Zeolite that either aren't common or aren't present in other programming languages. There are numerous features in addition to those listed here, but I selected these based on how unique they might be, vs. other Zeolite features that are variations on features from other languages.

This page is current as of Zeolite version `0.24.1`. See the [main project readme](https://github.com/ta0kira/zeolite) for a more complete discussion of Zeolite.

<details>
  <summary><b>A Note About Syntax Highlighting</b></summary>

GitHub is a great platform for hosting projects, but its support for new programming languages is lacking. In particular, it doesn't support custom syntax highlighting, and it suppresses colors specified in pre-formatted HTML blocks. This means that code examples that might otherwise look nice end up monochrome with at most bold and italics.

Unfortunately, I don't think there's a straightforward way to view this page with the intended highlighting, but the [code examples](https://github.com/ta0kira/zeolite/tree/master/example) have been exported to their own syntax-highlighted HTML pages, and there is also [syntax highlighting for Visual Studio Code](https://github.com/ta0kira/zeolite/releases), which you can use to browse the Zeolite files in a clone of the [main repo](https://github.com/ta0kira/zeolite).

You can also take a look at the code example that [highlighted itself](https://ta0kira.github.io/zeolite/example/highlighter/).

</details>

<details>
  <summary><b>Quick Zeolite Intro</b></summary>

Just to set expectations up front, Zeolite _isn't_ production-ready and it only supports POSIX-compliant operating systems such as Linux and MacOS. (Sorry, no Windows support at the moment.) Although it was designed and implemented as a practical language, as of this writing the team consists of one person with a day job.

---

Zeolite is a statically-typed, general-purpose, compiled language. It uses "categories", which are much like "classes" in other languages, but with a key difference:

1. A "class" tends to mean a group of objects with common features, i.e., a mathematical equivalence class.
2. A "category" includes additional structure between the members of the class, i.e., category theory.

Specifically as it relates to generics (e.g., `template`s in C++, generics in Java), most languages don't support converting between instances with different parameters, whereas [Zeolite does](https://github.com/ta0kira/zeolite?tab=readme-ov-file#parameter-variance) (e.g., `Append<Base>` → `Append<Derived>`), which has a major impact on program design. I won't go into detail about that in this doc (very large topic!), but this is why Zeolite doesn't have "classes."

---

Here is a basic code example to illustrate the style of the language:

<pre style='color:#1f1c1b;background-color:#f6f8fa;'>
<span style='color:#898887;'>// Declarations only include publicly-visible features.</span>
<span style='color:#898887;'>// No constructors or default construction!</span>

<b>concrete</b> <b><span style='color:#0057ae;'>MyObject</span></b><span style='color:#c02040;'>&lt;</span><i><span style='color:#0057ae;'>#x</span></i><span style='color:#c02040;'>&gt;</span> {  <span style='color:#898887;'>// &lt;- #x is a type parameter</span>
  <b>refines</b> <i><span style='color:#0057ae;'>Formatted</span></i>  <span style='color:#898887;'>// You can only inherit interfaces.</span>

  <span style='color:#898887;'>// A type-scoped function, similar to static in C++.</span>
  <span style='color:#898887;'>// This takes the place of a constructor, if you want to create instances.</span>
  <span style='color:#644a9b;'>@type</span> new (<i><span style='color:#0057ae;'>#x</span></i>, <i><span style='color:#0057ae;'>String</span></i>) <b><span style='color:#006e28;'>-&gt;</span></b> (<span style='color:#0057ae;'>MyObject</span><span style='color:#c02040;'>&lt;</span><i><span style='color:#0057ae;'>#x</span></i><span style='color:#c02040;'>&gt;</span>)

  <span style='color:#898887;'>// A value-scoped function, similar to member functions in most languages.</span>
  <span style='color:#644a9b;'>@value</span> value () <b><span style='color:#006e28;'>-&gt;</span></b> (<i><span style='color:#0057ae;'>#x</span></i>)

  <span style='color:#898887;'>// Inheriting the Formatted interface requires defining the &quot;formatted&quot;</span>
  <span style='color:#898887;'>// function, but you don't need to re-declare it here because:</span>
  <span style='color:#898887;'>//</span>
  <span style='color:#898887;'>// 1. Needless compiler errors if you make a copy-and-paste errors.</span>
  <span style='color:#898887;'>// 2. Skipping re-declaration encourages thinking of interfaces in terms of</span>
  <span style='color:#898887;'>//    their semantics vs. their individual functions.</span>
  <span style='color:#898887;'>// 3. Much less refactoring if you tweak the types used in the interface.</span>
}</pre>

<pre style='color:#1f1c1b;background-color:#f6f8fa;'>
<span style='color:#898887;'>// Definitions contain members and procedures.</span>
<span style='color:#898887;'>// There is no combined declaration+definition syntax, unlike C++, Java, etc.</span>

<b>define</b> <b><span style='color:#0057ae;'>MyObject</span></b> {
  <span style='color:#898887;'>// Member variables.</span>
  <span style='color:#898887;'>// There's no direct access to members of other objects; getters are required!</span>
  <span style='color:#644a9b;'>@value</span> <i><span style='color:#0057ae;'>#x</span></i> value
  <span style='color:#644a9b;'>@value</span> <i><span style='color:#0057ae;'>String</span></i> comment

  new (value, comment) {
    <span style='color:#898887;'>// Construct an object by positionally setting its members.</span>
    <b>return</b> <span style='color:#0057ae;'>MyObject</span><span style='color:#c02040;'>&lt;</span><i><span style='color:#0057ae;'>#x</span></i><span style='color:#c02040;'>&gt;</span>{ value, comment }
  }

  formatted () {
    <b>return</b> comment
  }

  value () {
    <b>return</b> value
  }

  <span style='color:#898887;'>// This is a private function, not visible outside of MyObject.</span>
  <span style='color:#644a9b;'>@value</span> comment () <b><span style='color:#006e28;'>-&gt;</span></b> (<i><span style='color:#0057ae;'>String</span></i>)
  comment () {
    <b>return</b> comment
  }
}</pre>

Lastly, there are three types of source files:

1. `.0rx`: Contains declarations and definitions. This is all you need for a small program.
2. `.0rp`: Contains only declarations. This is needed in order to make code visible to other source files.
3. `.0rt`: Contains multiple `testcase`s each with declarations, definitions, and individual `unittest`s.

</details>

## 1. Testing for Compiler Errors

One of the more difficult things to test in compiled languages is the compiler's handling of _disallowed_ usage of your code.

The `zeolite` CLI has a test-execution mode that supports both "normal" tests and tests that expect either compiler errors or runtime errors, although the latter aren't necessarily useful for routine Zeolite development.

<pre style='color:#1f1c1b;background-color:#f6f8fa;'>
<b><span style='color:#bf0303;background:#f7e6e6;'>testcase</span></b> <span style='color:#bf0303;'>&quot;my normal test&quot;</span> {
  <span style='color:#04e040;'>success</span> <span style='color:#0057ae;'>TestChecker</span>  <span style='color:#898887;'>// &lt;- TestChecker enables lib/testing support</span>
}

<b>unittest</b> <b><span style='color:#0057ae;'>someMatchTest</span></b> {
  <span style='color:#006e28;'>\</span> <span style='color:#b08000;'>123.001</span> <b><span style='color:#c02040;'>`</span></b><span style='color:#0057ae;'>Matches</span><span style='color:#644a9b;'>:</span>with<b><span style='color:#c02040;'>`</span></b> <span style='color:#0057ae;'>CheckFloat</span><span style='color:#644a9b;'>:</span>closeTo(<span style='color:#b08000;'>123.0</span>, <span style='color:#006e28;'>epsilon:</span> <span style='color:#b08000;'>0.01</span>)
}</pre>

<pre style='color:#1f1c1b;background-color:#f6f8fa;'>
<b><span style='color:#bf0303;background:#f7e6e6;'>testcase</span></b> <span style='color:#bf0303;'>&quot;my compiler test&quot;</span> {
  <span style='color:#04e040;'>error</span>                      <span style='color:#898887;'>// &lt;- expect a compiler error</span>
  <span style='color:#04e040;'>require</span> <span style='color:#04e040;'>compiler</span> <span style='color:#bf0303;'>&quot;Int&quot;</span>     <span style='color:#898887;'>// &lt;- require the compiler to mention &quot;Int&quot;</span>
  <span style='color:#04e040;'>require</span> <span style='color:#04e040;'>compiler</span> <span style='color:#bf0303;'>&quot;String&quot;</span>  <span style='color:#898887;'>// &lt;- require the compiler to mention &quot;String&quot;</span>
}

<b>unittest</b> <b><span style='color:#0057ae;'>badAssignment</span></b> {
  <i><span style='color:#0057ae;'>Int</span></i> value <b><span style='color:#006e28;'>&lt;-</span></b> <span style='color:#bf0303;'>&quot;not an integer&quot;</span>
}</pre>

This was primarily developed for functional testing of the `zeolite` compiler itself, but you can also freely use it to verify that something you think shouldn't be allowed actually isn't allowed.

## 2. Generating Template Files for C++ Extensions

One of the design philosophies of Zeolite is that there is a lot of sophisticated library code out there written in C and C++ that shouldn't need to be rewritten in Zeolite. As such, a core feature of Zeolite is streamlining of C++ extensions.

If you want to write a C++ extension, you can start by declaring the Zeolite category, then run `zeolite --templates your/project/path`.

<pre style='color:#1f1c1b;background-color:#f6f8fa;'>
<span style='color:#898887;'>// my-extension.0rp</span>

<b>concrete</b> <b><span style='color:#0057ae;'>MyExtension</span></b> {
  <span style='color:#644a9b;'>@type</span> new () <b><span style='color:#006e28;'>-&gt;</span></b> (<span style='color:#0057ae;'>MyExtension</span>)
  <span style='color:#644a9b;'>@value</span> someFunction () <b><span style='color:#006e28;'>-&gt;</span></b> ()
}</pre>

```cpp
// Generated Extension_MyExtension.cpp contains something like...

struct ExtType_MyExtension : public Type_MyExtension {
  inline ExtType_MyExtension(Category_MyExtension& p, Params<0>::Type params) : Type_MyExtension(p, params) {}

  ReturnTuple Call_new(const ParamsArgs& params_args) const final {
    TRACE_FUNCTION("MyExtension.new")
    // TODO: Implement MyExtension.new.
    // @type function declared at line 4 column 3 of your/project/path/my-extension.0rp
    // Arg Types:    ()
    // Return Types: (MyExtension)
    // Type Params:  <>
    RAW_FAIL("MyExtension.new is not implemented (see Extension_MyExtension.cpp)")
  }
};

struct ExtValue_MyExtension : public Value_MyExtension {
  inline ExtValue_MyExtension(S<const Type_MyExtension> p, const ParamsArgs& params_args) : Value_MyExtension(std::move(p)) {}

  ReturnTuple Call_someFunction(const ParamsArgs& params_args) final {
    TRACE_FUNCTION("MyExtension.someFunction")
    // TODO: Implement MyExtension.someFunction.
    // @value function declared at line 5 column 3 of your/project/path/my-extension.0rp
    // Arg Types:    ()
    // Return Types: ()
    // Type Params:  <>
    RAW_FAIL("MyExtension.someFunction is not implemented (see Extension_MyExtension.cpp)")
  }
};
```

After you implement the C++ logic, you can add the name of the extension `.cpp` to your `.zeolite-module` (build file) to automatically compile in support for your C++-backed category.

## 3. Type Interfaces

Many languages allow type-level functions, such as `static` functions in C++ and Java. Zeolite also allows you to declare interfaces that require such functions.

<pre style='color:#1f1c1b;background-color:#f6f8fa;'>
<span style='color:#644a9b;'>@type</span> <b>interface</b> <b><span style='color:#0057ae;'>ParseString</span></b> {
  <span style='color:#898887;'>// Analogous to a virtual static function in a C++ class, if such a thing existed.</span>
  parse (<i><span style='color:#0057ae;'>String</span></i>) <b><span style='color:#006e28;'>-&gt;</span></b> (<b>#self</b>)
}</pre>

In this example, `ParseString` requires a type-level function that takes a `String` and returns `#self`, where `#self` is whatever type is implementing the interface.

<pre style='color:#1f1c1b;background-color:#f6f8fa;'>
<b>concrete</b> <b><span style='color:#0057ae;'>Message</span></b> {
  <b>defines</b> <span style='color:#0057ae;'>ParseString</span>  <span style='color:#898887;'>// &lt;- &quot;defines&quot; is for @type interfaces</span>

  <span style='color:#898887;'>// no need to redeclare interface functions</span>
}

<b>define</b> <b><span style='color:#0057ae;'>Message</span></b> {
  <span style='color:#644a9b;'>@value</span> <i><span style='color:#0057ae;'>String</span></i> message

  parse (value) {
    <b>return</b> <b>#self</b>{ value }
  }
}</pre>

Also notice that we don't need to specify a type parameter when using `ParseString` because `#self` takes care of inferring the return type. (Note that there are caveats to `#self`, since it's a [covariant parameter](https://en.wikipedia.org/wiki/Covariance_and_contravariance_(computer_science)).)

To use this function, we can call it directly or we can call it on a type parameter.

<pre style='color:#1f1c1b;background-color:#f6f8fa;'>
<span style='color:#898887;'>// Just call it directly.</span>
<span style='color:#0057ae;'>Message</span> message1 <b><span style='color:#006e28;'>&lt;-</span></b> <span style='color:#0057ae;'>Message</span><span style='color:#644a9b;'>.</span>parse(<span style='color:#bf0303;'>&quot;message1&quot;</span>)
</pre>

<pre style='color:#1f1c1b;background-color:#f6f8fa;'>
<span style='color:#898887;'>// Call it via a type parameter.</span>

<b>concrete</b> <b><span style='color:#0057ae;'>MyHelper</span></b> {
  <span style='color:#644a9b;'>@type</span> parse&lt;<i><span style='color:#0057ae;'>#x</span></i>&gt;           <span style='color:#898887;'>// &lt;- #x is a type parameter</span>
    <i><span style='color:#0057ae;'>#x</span></i> <b>defines</b> <span style='color:#0057ae;'>ParseString</span>  <span style='color:#898887;'>// &lt;- #x must meet this requirement</span>
  (<i><span style='color:#0057ae;'>String</span></i>) <b><span style='color:#006e28;'>-&gt;</span></b> (<i><span style='color:#0057ae;'>#x</span></i>)          <span style='color:#898887;'>// &lt;- the usual arg/return spec</span>
}

<b>define</b> <b><span style='color:#0057ae;'>MyHelper</span></b> {
  parse (value) {
    <b>return</b> <i><span style='color:#0057ae;'>#x</span></i><span style='color:#644a9b;'>.</span>parse(value)  <span style='color:#898887;'>// &lt;- we know #x defines ParseString</span>
  }
}

<span style='color:#898887;'>// ...</span>

<span style='color:#0057ae;'>Message</span> message2 <b><span style='color:#006e28;'>&lt;-</span></b> <span style='color:#0057ae;'>MyHelper</span><span style='color:#644a9b;'>.</span>parse&lt;<span style='color:#0057ae;'>Message</span>&gt;(<span style='color:#bf0303;'>&quot;message2&quot;</span>)</pre>

This is particularly useful for generic factory interfaces and type-level attributes.

## 4. Type Intersections

Sometimes you want to take an argument, pass a return, or store a variable whose underlying type implements more than one interface, but you don't want to require a specific child type that implements all of those interfaces.

For example, suppose you want to take an argument that implements both `A` and `B`. In C++ you could use a `template` (with duck typing 😱) and in Java you could use a generic (with something like `<T extends A & B>`), but why waste your time with added complexity? You also can't use those approaches for local-variable types.

In Zeolite you can just use `[A & B]` as a first-class type (almost) anywhere that types are allowed.

<pre style='color:#1f1c1b;background-color:#f6f8fa;'>
<b><span style='color:#006e28;'>[</span></b><span style='color:#0057ae;'>SetReader</span><span style='color:#c02040;'>&lt;</span><i><span style='color:#0057ae;'>Int</span></i><span style='color:#c02040;'>&gt;</span> <span style='color:#006e28;'>&amp;</span> <i><span style='color:#0057ae;'>DefaultOrder</span></i><span style='color:#c02040;'>&lt;</span><i><span style='color:#0057ae;'>Int</span></i><span style='color:#c02040;'>&gt;</span><b><span style='color:#006e28;'>]</span></b> values <b><span style='color:#006e28;'>&lt;-</span></b> <span style='color:#0057ae;'>HashedSet</span><span style='color:#c02040;'>&lt;</span><i><span style='color:#0057ae;'>Int</span></i><span style='color:#c02040;'>&gt;</span><span style='color:#644a9b;'>.</span>new()<span style='color:#644a9b;'>.</span>append(<span style='color:#b08000;'>1</span>)<span style='color:#644a9b;'>.</span>append(<span style='color:#b08000;'>2</span>)

<span style='color:#898887;'>// values is usable as DefaultOrder&lt;Int&gt;</span>
<b>traverse</b> (values<span style='color:#644a9b;'>.</span>defaultOrder() <b><span style='color:#006e28;'>-&gt;</span></b> <i><span style='color:#0057ae;'>Int</span></i> value) {

  <span style='color:#898887;'>// values is usable as SetReader&lt;Int&gt;</span>
  <b>if</b> (!values<span style='color:#644a9b;'>.</span>member(value)) {
    <b>fail</b>(<span style='color:#bf0303;'>&quot;HashedSet is broken&quot;</span>)
  }

}</pre>

In this example, we _could_ just make `values` a `HashedSet<Int>`, but that's more specific than we need, and it also exposes extra functionality that might cause the code to be error-prone.

Zeolite also has type unions (e.g., `[A | B]`) which have fewer applications. (In Zeolite, type intersections are [products](https://en.wikipedia.org/wiki/Product_(category_theory)) and type unions are [coproducts](https://en.wikipedia.org/wiki/Coproduct) in the category of implicit type conversions, which creates a [lattice](https://en.wikipedia.org/wiki/Lattice_(order)).)

## 5. Named Return Values

Many languages let you return multiple values, but Zeolite takes it a step further by allowing you to name the return values and set them anywhere in the function, _without_ needing an explicit `return` statement.

<pre style='color:#1f1c1b;background-color:#f6f8fa;'>
<b>concrete</b> <b><span style='color:#0057ae;'>PowersOfTwo</span></b> {
  <span style='color:#644a9b;'>@type</span> nextAfter (<i><span style='color:#0057ae;'>Int</span></i>) <b><span style='color:#006e28;'>-&gt;</span></b> (<i><span style='color:#0057ae;'>Int</span></i>, <i><span style='color:#0057ae;'>Int</span></i>)
}

<b>define</b> <b><span style='color:#0057ae;'>PowersOfTwo</span></b> {
  nextAfter (x) (y, n) {  <span style='color:#898887;'>// &lt;- return values are named &quot;y&quot; and &quot;n&quot;</span>
    y <b><span style='color:#006e28;'>&lt;-</span></b> <span style='color:#b08000;'>1</span>
    n <b><span style='color:#006e28;'>&lt;-</span></b> <span style='color:#b08000;'>0</span>
    <b>while</b> (y &lt; x) {
      y <b><span style='color:#006e28;'>&lt;-</span></b> <span style='color:#b08000;'>2</span>*y
      n <b><span style='color:#006e28;'>&lt;-</span></b> n+<span style='color:#b08000;'>1</span>
    }
  }  <span style='color:#898887;'>// &lt;- compiler ensures that y and n are set before implicit return</span>
}</pre>

The example above sets both return values at the same time, but this is also useful in situations where you want to set them in completely separate parts of an algorithm.

You can also `return _` to "accept" the current assigned values, or `return 0, 0` (etc.) to supersede the assigned values.

## 6. Temporarily Hiding Variables

One of the most error-prone situations in compiled languages is having multiple variables of the same type visible in the same scope. It's very easy to get them mixed up, and it can create testability issues.

For this reason, Zeolite allows you to hide or mark as read-only variables within a specific scope of a procedure.

<pre style='color:#1f1c1b;background-color:#f6f8fa;'>
<b>scoped</b> {
  <i><span style='color:#0057ae;'>Int</span></i> i <b><span style='color:#006e28;'>&lt;-</span></b> <span style='color:#b08000;'>0</span>
  <i><span style='color:#0057ae;'>Int</span></i> max <b><span style='color:#006e28;'>&lt;-</span></b> <span style='color:#b08000;'>10</span>
} <b>in</b> <b>while</b> (i &lt; max) {
  <b><i><span style='color:#8060c0;'>$Hidden[</span></i></b><i><span style='color:#8060c0;'>max</span></i><b><i><span style='color:#8060c0;'>]$</span></i></b>  <span style='color:#898887;'>// &lt;- we don't need max to be visible</span>
  <b><i><span style='color:#8060c0;'>$ReadOnly[</span></i></b><i><span style='color:#8060c0;'>i</span></i><b><i><span style='color:#8060c0;'>]$</span></i></b>  <span style='color:#898887;'>// &lt;- don't allow i to be modified</span>

  <i><span style='color:#0057ae;'>Int</span></i> foo <b><span style='color:#006e28;'>&lt;-</span></b> max+i  <span style='color:#898887;'>// &lt;- compiler error, since max isn't visible</span>
  i <b><span style='color:#006e28;'>&lt;-</span></b> <span style='color:#b08000;'>123</span>          <span style='color:#898887;'>// &lt;- compiler error, since i isn't writable</span>
} <b>update</b> {
  i <b><span style='color:#006e28;'>&lt;-</span></b> i+<span style='color:#b08000;'>1</span>  <span style='color:#898887;'>// &lt;- i is still modifiable here</span>
}</pre>

Note that hiding a variable doesn't hide it from the compiler itself! You can't hide a variable and create a new one with the same name.

## 7. Composable Test Matchers

Zeolite prioritizes testing and testability, and as such comes with a testing library ([`lib/testing`](https://github.com/ta0kira/zeolite/tree/master/lib/testing)) with composable object matchers for use in unit tests.

For example, if you have an object composed of multiple attributes, you can easily implement custom matching for it.
1. Inherit the `TestCompare` `@value interface`.

   <pre style='color:#1f1c1b;background-color:#f6f8fa;'>
   <span style='color:#898887;'>// my-composite-object.0rp</span>

   <b>concrete</b> <b><span style='color:#0057ae;'>MyCompositeObject</span></b> {
     <span style='color:#898887;'>// *** 1. Inherit the TestCompare @value interface. ***</span>
     <b>refines</b> <span style='color:#0057ae;'>TestCompare</span><span style='color:#c02040;'>&lt;</span><span style='color:#0057ae;'>MyCompositeObject</span><span style='color:#c02040;'>&gt;</span>

     <span style='color:#644a9b;'>@type</span> new (<i><span style='color:#0057ae;'>String</span></i> <span style='color:#006e28;'>message:</span>, <i><span  style='color:#0057ae;'>Int</span></i> <span style='color:#006e28;'>code:</span>) <b><span style='color:#006e28;'>-&gt;</span></b> (<span style='color:#0057ae;'>MyCompositeObject</span>)

     <span style='color:#644a9b;'>@value</span> message () <b><span style='color:#006e28;'>-&gt;</span></b> (<i><span style='color:#0057ae;'>String</span></i>)
     <span style='color:#644a9b;'>@value</span> code () <b><span style='color:#006e28;'>-&gt;</span></b> (<i><span style='color:#0057ae;'>Int</span></i>)
   }</pre>
   
2. Implement the `testCompare` function.

   <pre style='color:#1f1c1b;background-color:#f6f8fa;'>
   <span style='color:#898887;'>// my-composite-object.0rx</span>

   <b>define</b> <b><span style='color:#0057ae;'>MyCompositeObject</span></b> {
     <span style='color:#644a9b;'>@value</span> <i><span style='color:#0057ae;'>String</span></i> message
     <span style='color:#644a9b;'>@value</span> <i><span style='color:#0057ae;'>Int</span></i> code

     new (message, code) {
       <b>return</b> <b>delegate</b> <b><span style='color:#006e28;'>-&gt;</span></b> <b>#self</b>
     }

     message () { <b>return</b> message }
     code () { <b>return</b> code }

     <span style='color:#898887;'>// *** 2. Implement the testCompare function. ***</span>
     testCompare (actual, report) {
       <span style='color:#006e28;'>\</span> <span style='color:#0057ae;'>MultiChecker</span><span style='color:#644a9b;'>.</span>new(report)
           <span style='color:#644a9b;'>.</span>tryCheck(
               <span style='color:#006e28;'>title:</span> <span style='color:#bf0303;'>&quot;message&quot;</span>,
               actual<span style='color:#644a9b;'>.</span>message(),
               <span style='color:#0057ae;'>CheckValue</span><span style='color:#644a9b;'>:</span>equals(message))
           <span style='color:#644a9b;'>.</span>tryCheck(
               <span style='color:#006e28;'>title:</span> <span style='color:#bf0303;'>&quot;code&quot;</span>,
               actual<span style='color:#644a9b;'>.</span>code(),
               <span style='color:#0057ae;'>CheckValue</span><span style='color:#644a9b;'>:</span>equals(code))
     }
   }</pre>
   
3. Use it in a test.

   <pre style='color:#1f1c1b;background-color:#f6f8fa;'>
   <span style='color:#898887;'>// my-composite-object.0rt</span>

   <b><span style='color:#bf0303;background:#f7e6e6;'>testcase</span></b> <span style='color:#bf0303;'>&quot;MyCompositeObject tests&quot;</span> {
     <span style='color:#04e040;'>success</span> <span style='color:#0057ae;'>TestChecker</span>  <span style='color:#898887;'>// &lt;- TestChecker enables lib/testing support</span>
   }

   <b>unittest</b> <b><span style='color:#0057ae;'>matching</span></b> {
     <span style='color:#0057ae;'>MyCompositeObject</span> value1 <b><span style='color:#006e28;'>&lt;-</span></b> <span style='color:#0057ae;'>MyCompositeObject</span><span style='color:#644a9b;'>.</span>new(<span style='color:#006e28;'>message:</span> <span style='color:#bf0303;'>&quot;message1&quot;</span>, <span style='color:#006e28;'>code:</span> <span style='color:#b08000;'>123</span>)
     <span style='color:#0057ae;'>MyCompositeObject</span> value2 <b><span style='color:#006e28;'>&lt;-</span></b> <span style='color:#0057ae;'>MyCompositeObject</span><span style='color:#644a9b;'>.</span>new(<span style='color:#006e28;'>message:</span> <span style='color:#bf0303;'>&quot;message2&quot;</span>, <span style='color:#006e28;'>code:</span> <span style='color:#b08000;'>456</span>)

     <span style='color:#898887;'>// *** 3. Use it in a test. ***</span>
     <span style='color:#006e28;'>\</span> value1 <b><span style='color:#c02040;'>`</span></b><span style='color:#0057ae;'>Matches</span><span style='color:#644a9b;'>:</span>with<b><span style='color:#c02040;'>`</span></b> <span style='color:#0057ae;'>CheckValue</span><span style='color:#644a9b;'>:</span>using(value2)
   }</pre>
   
4. See the errors.

   ```text
   In unittest matching [line 7 column 1 of my-composite-object.0rt]
     TestChecker failures:
       Check #1: Matches with matches MyCompositeObject
           From unittest matching at line 11 column 3 of my-composite-object.0rt
         ---
         message: value equals
           "message1" does not equal "message2"
         ---
         code: value equals
           "123" does not equal "456"
   ```

Most importantly, you can now compose matching of `MyCompositeObject` with that of other objects if it's a member of another object, stored in a container, etc.

---

## Outroduction

See [the main GitHub page](https://github.com/ta0kira/zeolite) for more details about the language and how to install it. The [standard libraries](https://github.com/ta0kira/zeolite/tree/master/lib) are probably the best code examples at this point.

Also see the newest code example [`ZeoliteHighlight`](https://github.com/ta0kira/zeolite/tree/master/example/highlighter), which generated a [syntax-highlighted HTML page](https://ta0kira.github.io/zeolite/example/highlighter/) of its own code.

Thanks for reading!