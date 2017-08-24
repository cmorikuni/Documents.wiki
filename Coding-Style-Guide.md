## IDE Linters
Code linters will report any code typos to you when you're learning to code. Make sure your code is style guide compliant with these essential code linters.

* [Atom](http://atomlinter.github.io)
* [Sublime](http://www.sublimelinter.com)
* [VS](https://marketplace.visualstudio.com/vscode/Linters?sortBy=Downloads)

## General
BE CONSISTENT. SPELLING COUNTS.

If you're editing code, take a few minutes to look at the code around you and determine its style. If they use spaces around all their arithmetic operators, you should too. If their comments have little boxes of hash marks around them, make your comments have little boxes of hash marks around them too.

The point of having style guidelines is to have a common vocabulary of coding so people can concentrate on what you're saying rather than on how you're saying it. We present global style rules here so people know the vocabulary, but local style is also important. If code you add to a file looks drastically different from the existing code around it, it throws readers out of their rhythm when they go to read it. Avoid this.

* Restyle the whole file or fit the style that's already in use.
* Naming:

      ```
      functionNamesLikeThis
      variableNamesLikeThis
      ClassNamesLikeThis
      EnumNamesLikeThis
      methodNamesLikeThis
      CONSTANT_VALUES_LIKE_THIS
      foo.namespaceNamesLikeThis.bar (<company name>.<product name>.<top level module>.<bottom level module>)
      filenameslikethis.js
      ```
* Coding format, similar to C++ rules:
      ```
      // Curly Braces & Spacing
      if (x + y) {
        // ...
      } else {
        // ...
      }

      // Multiline initialization
      // Object
      var inset = {
        top: 10,
        bottom: 7
      }

      // Array
      this.row = [
        'abc',
        '123'
      ]

      // Method
      dom.createDom(dom.TagName.DIV, {
          id: 'foo',
          className: 'some-class'
      }, 'Hello, world');

      // Value alignment: DO NOT tab out to line up values
      CORRECT.proto = {
        a: 0,
        b: 1,
        longName: 2
      }

      WRONG.proto = {
        a:        0,
        b:        1,
        longName: 2
      }

      // Four-space, wrap at 80.  Works with very long function names, survives
      // renaming without reindenting, low on space.
      goog.foo.bar.doThingThatIsVeryDifficultToExplain = function(
          veryDescriptiveArgumentNumberOne, veryDescriptiveArgumentTwo,
          tableModelEventHandlerProxy, artichokeDescriptorAdapterIterator) {
        // ...
      };

      // Four-space, one argument per line.  Works with long function names,
      // survives renaming, and emphasizes each argument.
      goog.foo.bar.doThingThatIsVeryDifficultToExplain = function(
          veryDescriptiveArgumentNumberOne,
          veryDescriptiveArgumentTwo,
          tableModelEventHandlerProxy,
          artichokeDescriptorAdapterIterator) {
        // ...
      };

      // Parenthesis-aligned indentation, wrap at 80.  Visually groups arguments,
      // low on space.
      function foo(veryDescriptiveArgumentNumberOne, veryDescriptiveArgumentTwo,
                   tableModelEventHandlerProxy, artichokeDescriptorAdapterIterator) {
        // ...
      }

      // Parenthesis-aligned, one argument per line.  Emphasizes each
      // individual argument.
      function bar(veryDescriptiveArgumentNumberOne,
                   veryDescriptiveArgumentTwo,
                   tableModelEventHandlerProxy,
                   artichokeDescriptorAdapterIterator) {
        // ...
      }
      ```
* Use single space between operators `if (x + y) {}`.
* Use variable names that make sense. arg1, arg2 do not make sense.
* DO NOT use single character variable names.
* Indents must be 2 spaces at a time.  DO NOT use tabs.
* Remove all trailing whitespace.
* Use comments to explain code: what does it cover, what purpose does it serve, why is this solution preferred?
* DO NOT leave commented code in the code base WITHOUT comments.
* Mark uncompleted code with a TODO comment.
* Use block separation:
      ```
      #video {
        margin-top: 1em;
      }

      if (x && y) {
        print "TEST";
      } else {
        print "BOO";
      }

      if (x && y)
      {
        print "TEST";
      }
      else
      {
        print "BOO";
      }
      ```
* DO NOT hardcode numbers. Declare and comment them.
* DO NOT hardcode strings. Use resource files or declare strings in a global file.
* Always use relative paths.
* Avoid long methods. Methods should be kept to under 25 lines of code.
* Avoid large files. Files should be kept to under 1000 lines of code.
* Comment any complex or weird logic.
* Initialization of a variable to anything other than 0, -1, null, etc requires comments on why that was choosen.

## HTML/CSS
* Use ARIA for ADA compliance in all sites.
* Always use LESS and automate compilation using Gulp, Grunt, etc.
* Omit the protocol portion of a URL (no http or https).
* Provide alt element for multimedia content.
* All presentation must be in style sheets.
* All behaviors must be in scripts.
* All documents and templates (does NOT refer to CMS templates) must contain only HTML.
* Use a new line for every block, list, or table element and indent with 2 spaces.
* Use double ("") quotes for values.
* Use valid CSS.  Validate with [CSS-validator](https://jigsaw.w3.org/css-validator/)
* Use meaningful or generic ID and class names. DO NOT be vague or use numbers.
* Assign meaningful div ids to main display blocks and element ids to call-to-action(s) on each page.
* Do not reuse the same div id for more than one div or element on the same page.
* DO NOT concatenate words (videoimage).  Use - instead (video-img) and abbreviate.
* Use semicolon (;) after every declaration.
* Use a space after colon (background: green).
* Separate selectors with new lines:
      ```
      h1,
      h2,
      h3 {
        font-weight: normal;
        line-height: 1.2;
      }
      ```
* Separate rules with new lines:
      ```
      html {
        background: #fff;
      }

      body {
        margin: auto;
      }
      ```
## JavaScript
* Always declare with `var`.
* Use `NAMES_LIKE_THIS` for constant values.
* Use `@const` to indicate a constant.
* DO NOT use the `const` keyword. It's not supported in IE.
* Always use semicolons and use them properly.
* Be careful of using `eval()`, there's probably a better way.
* Multiline strings should use string concatenation:

      var myString = 'I love the Oregon Ducks ' +
        'because they Win The Day.';

* Use `Array` and `Object` literals instead of constructors:
      ```
      var a = [x1, x2, x3];

      var o = {
        u: 0,
        o: 1,
      };
      ```
* DO NOT modify prototypes.
* `delete` is slower than reassigning values so assign to null unless you need to remove a property from an object's iterated list.
* ??? Use JSDoc comments & tags

## C&#35;
* DO NOT use Hungarian notation.
* Prefix member variables with underscore (_) to differentiate them from local variables.
* Boolean variables, properties and methods must be prefixed with "is":
      ```
      private bool isCompleted
      ```
* Use a new line to separate logical groups of code.
      ```
      string msgName = "Hello " + name;
      DateTime currTime = DateTime.Now;

      string message = msgName + ", the time is: " +
        currentTime.ToShortTimeString();

      MessageBox.Show(message);
      ```
* Use `#region`/`#endregion` to group related pieces of code together.
      ```
      Private Member Variables
      Private Properties
      Private Methods
      Constructors
      Public Properties
      Public Methods
      ```
* Methods should do only one thing. If it's doing more break it up.
* Strings should be converted to upper or lowercase before being compared.
* Use String.Empty instead of "".
* Use `enum` where required. DO NOT use numbers or string to indicate discrete values.
      ```
      // CORRECT
      enum MailType
      {
        Html,
        PlainText,
        Attachment
      }

      switch (mailType)
      {
        case MailType.Html:
          // something
        case MailType.PlainText:
          // something
        case MailType.Attachment:
          // something
      }

      // INCORRECT
      switch (mailType)
      {
        case "Html":
          // something
        case "PlainText":
          // something
        case "Attachment":
          // something
      }
      ```
* DO NOT store large objects in a session.
* Only catch specific exceptions. This will allow you to find errors within your code rather then masking them.

## PHP
* Utilize [PEAR coding standards](https://pear.php.net/manual/en/standards.php).