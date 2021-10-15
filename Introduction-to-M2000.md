You can read this [M2000paper.pdf](https://drive.google.com/file/d/1pHBjLVeaGkyMhyyfvXyvh42cJ3njY7wa). This pdf included in [M2000 Setup file from google drive](https://drive.google.com/file/d/1hjEO6XvAu-l7TTwPYmPEkZZrxAXPtA41/view).
<div>
<div dir="ltr"><br />
<h4><strong>Interactive Mode</strong></h4>
We can start m2000.exe at interactive mode, without providing a gsb file to execute. At a prompt &gt; we give so called manual commands, and we can define global entities like variables, functions and modules.<br /> <br />
<blockquote>&gt;Print &ldquo;Hello&rdquo;<br /> Hello</blockquote>
<br /> All commands are in English and Greek words, and we can use either language per command. So we can use a module using English commands, in a module using Greek commands. <br /> <br />
<h4>Console/Terminal&nbsp;</h4>
Internal terminal for manual commands. Use Linespace to insert spaces between lines. <br /> <br /> <br />
<ul>
<li>Commands to show directories, files, search text in files.</li>
</ul>
<ul>
<li>Used mostly in full screen, but can be change in size, position and transparency. Also we can create path to exclude unwanted parts, and create a form of irregular shape.</li>
</ul>
<div>
<ul>
<li>Graphics/Text can be mixed. Also there is a Background layer, and 32 layer above console as sprites/layers.</li>
</ul>
<ul>
<li>Editor for modules/functions with automatically color coding.&nbsp;</li>
</ul>
<ul>
<li>Help pop up window.</li>
</ul>
<ul>
<li>Can change character resolution in any time. Form 80, 40&nbsp;</li>
</ul>
<ul>
<li>We can execute a gsb without GUI or Terminal. We need to insert a Show command or use Input to open Terminal.&nbsp;</li>
</ul>
<ul>
<li>We can use M2000's Windows instead of terminal, or in front of terminal.&nbsp;</li>
</ul>
<ul>
<li>We can execute Os commands, or execute applications using Win command using filenames and command.</li>
</ul>
<ul>
<li>Save name (without quotes) save all modules/functions in that name. Ctrl+A save to same file after the first save.</li>
</ul>
<ul>
<li>Statements: NEW, START, FLUSH, CLEAR (see Help, write Help New)</li>
</ul>
<ul>
<li>Code executed on a "global" runnable object. When we call a named block of code (say a Module or a Function) then a new runnable object created for code execution.</li>
</ul>
<h4>Lexical Scope&nbsp;</h4>
<ul>
<li>Global Named Block Scope (Module, Function, Nested Module, Nested Function, Group, Group Module, Group Function, Nested Group)</li>
</ul>
<ul>
<li>Local Named Block Scope (Module, Function, Nested Module, Nested Function, Group, Group Module, Group Function, Nested Group)</li>
</ul>
<ul>
<li>Unnamed Block Scope (Lambda Function, Lambda Closure, Group Operator Function, Group Value, Group Set, Events Functions)</li>
</ul>
<ul>
<li>Static variables per runnable Object</li>
</ul>
<ul>
<li>Standard calling for modules and functions prevents merging of scope from outer or inner scope. A module<strong> can't </strong>read parent variables, and <strong>can't</strong> read variables from inner module.</li>
</ul>
<ul>
<li>Special calling can pass in a new runnable object the same lexical scope from already running object. This used for event handlers, and for user call back (we can call the calling object, by running a new object using same lexical scope).</li>
</ul>
<ul>
<li>We can change static variables (or add new static variables) in a threat from other thread, using thread id and executing a command (basically we execute a statement which is not part of thread, but in thread's runnable object, which certain is in idle state)</li>
</ul>
<ul>
<li>We can use optional types for parameters in functions and in modules. We can use named parameters to pass values using % before name, so %K=100 is different from K=100 which place a Boolean. Both Modules and Functions may have optional parameters, and char ? means "no value". If a parameter has no value, because we didn't provide at call, and has no starting value, then an error occur.</li>
</ul>
<ul>
<li>Passing values can be done by value as standard. Some objects provide pointers, so they pass a copy of pointer. We can define by reference using &amp;. References are strings, so we can place a string with appropriate information to the caller command. There is no optional for parameters by reference. Also for objects and if we use type at parameter list, there is no optional, we have to provide an object of the same kind. For containers using pointers, like pointer for array, for inventory and for stacks we can use <strong>as pointer</strong> for any of the three.</li>
</ul>
<h4>Runnable Objects&nbsp;</h4>
<ul>
<li>A runnable object uses lexical scope from module or function which execute.</li>
</ul>
<ul>
<li>Modules, functions and Threads executed on separate runnable objects. Threads are in same lexical scope with Thread Generator (a Module or a Function)</li>
</ul>
<ul>
<li>Subroutines executed on runnable object from calling module/function, inherit lexical scope from runnable object.</li>
</ul>
<ul>
<li>Any name generated in a runnable object deleted at the destruction time. So inner modules/functions are destroyed. Static variables are packed to parent runnable object to be used next time.</li>
</ul>
<h4>Stack for Values</h4>
<ul>
<li>A stack of values is an object special collection of values. Calling modules, functions, subroutines we pass arguments to a stack of values. This isn't used as return/process stack.&nbsp;</li>
</ul>
<ul>
<li>M2000 environment start with one stack for values, the global stack. Stack for values can hold any object/value. We READ from top (say position 1) and we put to top using PUSH, or at the end using DATA. So we can use it as LIFO or FIFO</li>
</ul>
</div>
<div>
<ul>
<li>Any module call any other module passing current stack values</li>
</ul>
</div>
<div>
<ul>
<li>Normally any function start with new stack for values&nbsp;</li>
</ul>
<ul>
<li>Using CALL we can call a function as Module (passing current stack)&nbsp;</li>
</ul>
<ul>
<li>We can open a temporary stack hiding current stack for values&nbsp;</li>
</ul>
</div>
<div>
<ul>
<li>Event Handler always use new stack for values&nbsp;</li>
</ul>
<ul>
<li>Passing by reference can be done, with a copy of a weak pointer.</li>
</ul>
</div>
<div>
<ul>
<li>We can pass by reference values/groups/functions but no modules/subroutines</li>
</ul>
<h4>A BASIC like Language&nbsp;</h4>
<ul>
<li>No case sensitive for names, except Labels</li>
</ul>
</div>
<div>
<ul>
<li>Use of $ and % at the end of names for strings and integers (can be any type, including double, with no decimal part) &nbsp;</li>
</ul>
<ul>
<li>Numeric computations done according to type (previous versions use double)..&nbsp;</li>
</ul>
<ul>
<li>Variables can by defined using a type or can be defined using the type as a result of an expression. Local Variables can' change type. One exception exist, when we pass a pointer of an object then variables change from numeric to objects. The other way isn't possible..&nbsp;</li>
</ul>
<ul>
<li>Array items have no types except for arrays of groups, when we defined as an array of that kind of object. We can place arrays in array items too, and pointers to objects and groups &nbsp;</li>
</ul>
<ul>
<li>Strings as UTF16LE, 2 byte character, can be big to 2Gbyte</li>
</ul>
</div>
<div>
<ul>
<li>Old basic commands LET, PRINT, DATA, READ, INPUT, IF, FOR, GOTO, GOSUB, END&nbsp;</li>
</ul>
<ul>
<li>Subroutines SUB/END SUB</li>
</ul>
<ul>
<li>Random Access files one field only (we can split field using commands)</li>
</ul>
<ul>
<li>Open command for files, Ansi (by default) and Wide when indicated with Wide clause. Using Locale statement we can change the way we read and write Ansi files. Wide files are in UTF16LE. Using Load.Doc for document type objects we can read any text file, using an internal algorithm to specify the type. We can direct Load.Doc to open in a specific format, and for Ansi we can specify the language id (1033 for english)&nbsp;</li>
</ul>
<ul>
<li>Using Document object we can save/load in Ascii (using Locale), Utf-8, Utf16LE and UTF16BE.&nbsp;</li>
</ul>
<ul>
<li>Optional Numbers in lines (can be used as labels too)</li>
</ul>
<ul>
<li>Labels (this is a label Label:). Labels with letters need a separate line, optionally comments after in same line.</li>
</ul>
<ul>
<li>Semi colon : split commands in line.&nbsp;</li>
</ul>
<ul>
<li>There is no Run command, we use module name instead. We can make a Module as Run, and we can place code inside this module. Then we can write Run (as module name) to execute this code. We can write some more "programs" and each one can be called by name.</li>
</ul>
<ul>
<li>File format GSB used for saving/loading M2000 scripts. They are in UTF-8 format, but we can load in any format as Document object support.&nbsp;</li>
</ul>
<ul>
<li>We can save code in scrabbled text, with a master key, provided by environment, or using own key. Using the master key we can run scrabbled scripts automatic&nbsp;</li>
</ul>
<h4>Basic Types&nbsp;</h4>
<ul>
<li>Double (as in Vb6)&nbsp;</li>
<li>Decimal (e.g. 1000@)&nbsp;</li>
<li>Currency (1000.23#)&nbsp;</li>
<li>Single (1.1212~)&nbsp;</li>
<li>Long (32bit, 100&amp; or 0xFFFFFFFF&amp;)&nbsp;</li>
<li>Integer (16Bit, 100% or 0xFFFF%)</li>
<li>Boolean (returned in comparisons as vbBoolean, but has double format as -1 and 0.&nbsp;</li>
</ul>
<ul>
<li>Integer Numbers (use % at the end of name), can be anyone from the above. An Decimal as an Integer (Name% is a name for this kind of variables). We can use hex as unsigned numbers 0xFFFFFFFF (using &amp; or % at the we get the sign version for there literals).&nbsp;</li>
</ul>
<ul>
<li>String (it is a BSTR as in VB6 and a string data type that is used by COM) (use $ at the end of name)</li>
<li>Structures in Memory Buffers (unsigned Byte, Integer, Long and Double, Single and Strings (pointers to BSTR or in integer arrays in buffer block). Structures may have unions and other structures.&nbsp;</li>
</ul>
We can make from Basic Types:</div>
<ul>
<li>Local Constants&nbsp;</li>
</ul>
<ul>
<li>Global Constants&nbsp;</li>
</ul>
<ul>
<li>Local Variables&nbsp;</li>
</ul>
<ul>
<li>Global Variables&nbsp;</li>
</ul>
<ul>
<li>Static variables (per runnable object)&nbsp;</li>
</ul>
<ul>
<li>Global Arrays&nbsp;</li>
</ul>
<ul>
<li>Local Arrays</li>
</ul>
<h4>Special Objects/Values&nbsp;</h4>
<ul>
<li>Document (linked list of paragraphs)</li>
</ul>
<div>
<ul>
<li>Event (Internal list of functions)&nbsp;</li>
</ul>
<ul>
<li>Enumerations (list of numeric constants with type the type of enumeration) &nbsp;</li>
</ul>
<ul>
<li>Lambda Function with closures&nbsp;</li>
</ul>
<ul>
<li>Auto Array, a nameless array, where (,) is an empty auto array.&nbsp;</li>
</ul>
<ul>
<li>Stack (for Values). We can move items from top to any position, and vis versa.&nbsp;</li>
</ul>
<ul>
<li>Arrays using () or without (as pointers to arrays)&nbsp;</li>
</ul>
<ul>
<li>Inventory, a list of keys, or keys and values. Unique Keys, can be string or numbers (internal strings). Use Hash Table.&nbsp;</li>
</ul>
<ul>
<li>Inventory queue, as Inventory but can take same keys&nbsp;</li>
</ul>
<ul>
<li>Buffer (memory chunk), we can make Structures for Buffers.&nbsp;</li>
</ul>
<ul>
<li>Com Objects&nbsp;</li>
</ul>
<ul>
<li>Form/Control (are com objects too, but are internal to environment)&nbsp;</li>
</ul>
<ul>
<li>Com Properties, as identifiers bind to an objects properties.</li>
</ul>
<h4>Import/Export&nbsp;</h4>
<ul>
<li>M2000 script file type is gsb as text in UTF8. Gsb files can be read in any of these encodings UTF8,UTF16LE, UTF16BE, ANSI, and with crlf, lf, lflf as line ending.</li>
</ul>
</div>
<div>
<ul>
<li>In scripts tab converted to 6 spaces at loading stage.</li>
</ul>
</div>
<div>
<ul>
<li>Open file in ANSI or UTF16LE format (using For Wide, in OPEN)</li>
</ul>
</div>
<div>
<ul>
<li>Can load/Save text in/from a Document object using UTF8,UTF16LE, UTF16BE, ANSI. (using Locale to specify the way to convert for Ascii)</li>
</ul>
</div>
<div>
<ul>
<li>Can open/make databases using DAO and SQL</li>
</ul>
</div>
<div>
<ul>
<li>Can read/write bmp and jpg files. Bitmap can be saved in strings. Png files and other types, using GDI+ can be loaded also in buffers.Png can be used as software sprites</li>
</ul>
</div>
<div>
<ul>
<li>Using Smooth statement (Smooth On/Off) we can use GDI+ for 2D graphics, using same commands for stantard GDI32 graphics</li>
</ul>
</div>
<div>
<ul>
<li>Can read ico, wmf, emf files.</li>
</ul>
<h4>Multimedia/Html&nbsp;</h4>
<ul>
<li>Video player. We can move back or in any position by time. We can set size of displayed video, and position. Video are played in terminal (console)</li>
</ul>
</div>
<div>
<ul>
<li>Music player. We can play wav and mid files. Also there is a Background statement with variation to play music in a background task.</li>
</ul>
</div>
<div>
<ul>
<li>Music Score Player. We can provide strings with a specific language for music score, for each voice (16 voices, the number 10 used for drum machine), assign an organ for each - except number 10. Score played using internal task manager.</li>
</ul>
<ul>
<li>Html Browsing. We can play radio, video, show images using Browser</li>
</ul>
<h4>&nbsp;Advanced topics&nbsp;</h4>
<ul>
<li>Block of code in curly brackets { }. Any block of code can be used for loop, using Loop command.</li>
</ul>
</div>
<div>
<ul>
<li>Multi line strings using curly brackets { }. Editor can know if content in curly brackets has commands or is a string.</li>
</ul>
</div>
<div>
<ul>
<li>Modules, Functions, Subroutines. May have Subroutines/Modules/Functions</li>
</ul>
</div>
<div>
<ul>
<li>There is no static modules/functions except for those Global modules/functions which first loaded. We can make temporary globals also.</li>
</ul>
</div>
<div>
<ul>
<li>Modules and Functions run on runnable objects. Subroutines are light parts of Modules and functions, without own runnable object (use the parent object)</li>
</ul>
</div>
<div>
<ul>
<li>A runnable object may have threads, other runnable objects, with parts of code to run in regular period of time, and we can handle them with a number (thread handler)</li>
</ul>
</div>
<div>
<ul>
<li>Modules/ Functions may have Static simple variables (not arrays with Brackets). Static list stay in parents runnable object, so a Module may have two or more set of static variables, if can be called from different runnable objects. A thread can see modules variables, but has own static variables, because it is a runnable object.</li>
</ul>
</div>
<div>
<ul>
<li>A runnable object, not a thread, may have functions as event handlers for forms and controls and for events from COM objects.</li>
</ul>
</div>
<div>
<ul>
<li>Lambda functions as first citizens</li>
</ul>
</div>
<div>
<ul>
<li>Groups as prototyped objects. A Class produce a factory function for groups. SuperClass as a common entity for common entities. Groups may have variables, properties, modules,functions, events, arrays, groups in groups, pointers to groups. Properties are groups also. Groups can get value, can return value, but by default return a copy of it, and merge a copy of any other. We can use pointers to groups. A group may have a name, or exist in a place (in a container, so its nameless). A group pointer can point to a group name or a group in a place or a group like a group in a place (nameless).</li>
</ul>
</div>
<div>
<ul>
<li>Arrays with parenthesis, like A(), can be copied</li>
</ul>
</div>
<div>
<ul>
<li>Auto Arrays like ((1,2),(3,4)) is an array with two items, and each item is an array with two items.</li>
</ul>
</div>
<div>
<ul>
<li>Containers: Stacks, Arrays without parenthesis like A, Inventories (map type list),used by pointers to them. We can assign a group, or other value, or other container, in any position/index/key to those containers.</li>
</ul>
</div>
<div>
<ul>
<li>User Structures to define memory blocks, Buffers. We can place/read in/from buffers unsigned numbers (byte, word, long), double (8 byte), and strings (one or two bytes per char). We can make structures in structures and unions. Structures used to make Buffers, memory with specific start and size, as arrays of structures.&nbsp;</li>
</ul>
<ul>
<li>We can declare objects as COM objects. Also we can declare forms/controls (they are com objects too, but they are internal M2000 environment's objects). We can declare OS functions and other functions from DLLs using C calls.</li>
</ul>
</div>
<div>
<ul>
<li>We can use Javascript/VbScript from M2000, exporting M2000 object to them.</li>
</ul>
<h4>Special Behavior&nbsp;</h4>
<ul>
<li>We can change later a local function or a module definition with a new one.</li>
</ul>
</div>
<div>
<ul>
<li>Decoration: We can change a module B inside a local module A before a calling of A with a module defined in the current module.</li>
</ul>
</div>
<div>
<ul>
<li>Groups (objects in M2000) may have modules/functions that can be changed later.</li>
</ul>
</div>
<div>
<ul>
<li>Calling a module, interpreter never check the argument list, just send arguments using stack for values, so the calling module is responsible to leave stack in a normal condition. Maybe we want to return values. This hold for function called as modules using Call statement.</li>
</ul>
</div>
<div>
<ul>
<li>Calling a user function in an expression can get any argument list and function's code is responsible to read values. If some values left in stack for values isn't problem, because stack destroyed at the exit.</li>
</ul>
</div>
<div>
<ul>
<li>In any case above two paragraphs, there are ways to inspect stack before read values. This means that a module or function can read passing argument to parameters in stages, and not at the beginning of execution of their code.</li>
</ul>
</div>
<div>
<ul>
<li>Modules can't called recursive except we call them using Call statement.</li>
</ul>
</div>
<div>
<ul>
<li>Functions has recursion at a limit of 3250 calls (3250 runnable objects).</li>
</ul>
</div>
<div>
<ul>
<li>Subroutines if never use block of codes can have big number of recursion, and this can be set to 100000 or more, using a special statement Recursion.Limit.</li>
</ul>
</div>
<div>
<ul>
<li>Block of codes, using curled brackets { } have an internal flag to repeat execution, and can be set for one time with Loop command.</li>
</ul>
</div>
<div>
<ul>
<li>We can load modules, or edit modules (we can rerwrite code) at execution time.</li>
</ul>
</div>
<div>
<ul>
<li>There is Eval() and Inline statement to parse expressions and code at running time.</li>
</ul>
</div>
<div>
<ul>
<li>We can call vbscript or javascript passing special object to execute back commands from these script languages and execute vbscripts or javascript scripts with call back to module which call them.</li>
</ul>
</div>
<div>
<ul>
<li>We can declare functions from a dll with c calls, or stdcalls.</li>
</ul>
</div>
<div>
<ul>
<li>We can use COM objects, with WithEvents, and we can define functions with event names using names object underscore event-name. These functions use parent scope.</li>
</ul>
</div>
<div>
<ul>
<li>We can declare GUI forms and controls and get events in functions using object dot event-name and parent scope too.</li>
</ul>
<h4>Sources of Values</h4>
<ul>Each piece of code has six sources for values:</ul>
</div>
<div>
<ul>
<li>Literal values (written in code)</li>
</ul>
</div>
<div>
<ul>
<li>From List of variables/arrays (this is a global list)</li>
</ul>
</div>
<div>
<ul>
<li>From List of Static variables (per runnable object)</li>
</ul>
</div>
<div>
<ul>
<li>From Current Stack of values (can be altered, in some ways)</li>
</ul>
</div>
<div>
<ul>
<li>Environment State. From internal read only variables (environment variables)</li>
</ul>
</div>
<div>
<ul>
<li>Files/Databases. Statements which work with files/databases.</li>
</ul>
<br /> <br /> Pointers to containers can be in List of variables, and in List of Static variables. We can get reference from static variables (from 9.5, using a copy in copy out mechanism). We can get reference to item of an array with parenthesis (from 9.5, using a copy in copy out mechanism). <br /> <br /> <br /> Groups are objects with members (values, code as modules, functions, operators, value part, set part, and can have inner groups in any level) in one of two mode: As named group, each value member is as separate entity in list of variables, so we can get a reference from a member of a group. As in position in a container, so there is no member in list of variables, and all members are inside a private container in group. Interpreter has no way to read members in from a group in a container. To manipulate group, interpreter has to attach it to variable list, and deploy all modules/functions in a global Modules/Functions list, using a copy in - copy out procedure, so the group has to take name. Members of group which are containers copied just by pointer.<br /> <br />
<h4>Sources of Code</h4>
There are eight places for source in M2000:&nbsp;</div>
<div><br />
<ul>
<li>Command line in M2000 terminal (or console)</li>
</ul>
</div>
<div>
<ul>
<li>List of Modules/Functions</li>
</ul>
</div>
<div>
<ul>
<li>In list of variables/arrays, in groups, events and or lambda functions in containers.</li>
</ul>
</div>
<div>
<ul>
<li>In list of variables/arrays, in events and in lambda functions.</li>
</ul>
</div>
<div>
<ul>
<li>In list of variables/arrays, in arrays when an array initialized with a group for all items.</li>
</ul>
</div>
<div>
<ul>
<li>In current stack as a reference for function.</li>
</ul>
</div>
<div>
<ul>
<li>In a string. We can use it with Inline command, or for expression with Eval() and Eval$().</li>
</ul>
</div>
<div>
<ul>
<li>In Disk in files.</li>
</ul>
<br /> A group which have a name, has all code in List of Modules/Functions. A group module in that place can be decorated (altered inner modules from calling statement), like other modules in list of modules/functions<br /> <br /> <br /> A function can be passed by reference, and this isn't the same as a reference in a value in list of values. A function pass code as reference, and if is a member of group, then pass after code the weak reference of group which belong. So when a new function created as a reference, get same code and same group name, so act as it is in group;<br /> <br /> <br /> Event is a special object with a signature for parameters and a list of functions (as handlers of event), which can be passed any time. Event objects may be member of a Group.<br /> <br />
<h4>Lambda functions</h4>
<br /> Lambda function is a special object, with one list of closures (variables), and a nameless function. A Closure is a private variable for lambda, which can be used in function, and hold value after the end of function execution. We make closures by using an existing variable, or a new one. Closures can be other lambda functions.<br /> <br /> <br /> When a lambda get a name in list of variables, say A, then a name A() created in list of modules/variables. Actual lambda object is pointed in var() at an index pointed in the pair ("A", index1). In Function A() is a call to an extern function in var index same as index1. Because passing arguments are stay in stack of values, when we use the call to extern function we pass the same stack of values, so it is the same as we call the function in lambda, but code of lambda function is always in list of variables/arrays.<br /> <br /> <br /> We can't get a second pointer for a lambda object. We get a new object, with a copy of closures (at the current state) and the code of function. We can use recursion using Lambda() or Lambda$() as name to call it, but closures get a copy in every call, so it is better to use a container, so in every call we get a copy with same pointer to container.<br /> <br /> <br /> A lambda in a group has access to group variables. We can assign a new lambda in a group member which is lambda, and in code of new lambda we can use group members. In recursion, at each call lambda function has same access to group variables.<br />
<h4>Unicode Support</h4>
<br /> Variable names can have any Unicode letter plus symbols dot, underscore, and non breaking space (nbsp), except symbols used for operators or other purposes. Internal editor colored properly variables when names follow the rules. So a variable may have space as nbsp and we can insert it using internal editor Shift Ctrl Space. (there is another space for numbers Shift Alt Space). <br /> <br /> <br /> <br /> Unicode supported for filenames, for files (using Open with Wide tag), in forms, controls, terminal. Not supported right to left Unicode (we can displayed it only with Report statement and in editor, but not in Print statement). <br />
<h4>Switches</h4>
<br /> We can alter the interpreter using switches (in command line, or by using Switches from M2000 terminal, or using Set Switches from code inside modules/funcitons. Use command Monitor to check switches. See Help Switches to see more info.<br /> <br /> <br /> <strong>TXT</strong> <br /> <br /> <br />
<blockquote>-TXT compare strings as binary (&gt; &lt; &gt;= &gt;= &lt;&gt; =) **by default**<br /> <br /> <br /> +TXT compare strings as text (&gt; &lt; &gt;= &gt;= &lt;&gt; =)</blockquote>
<br /> <br /> <strong>DEC</strong><br /> <br /> <br />
<blockquote>-DEC use decimal point as dot<br /> <br /> <br /> +DEC use decimal point as local (for code is always dot) ***by default***</blockquote>
<br /> <br /> <strong>DIV</strong><br /> <br />
<blockquote><br /> -DIV like VB6 with integers.</blockquote>
<blockquote>Not the same for Double (mod return fractions too) ***by default***<br /> <br /> <br />
<blockquote>Print 10 mod 2.3*2 is Print 10 mod (2.3*2)</blockquote>
<br /> <br /> +DIV like Python<br />
<blockquote>Print 10 mod 2.3*2 is Print (10 mod 2.3)*2</blockquote>
</blockquote>
<br /> <br /> <strong>PRI</strong><br /> <br />
<blockquote><br /> -PRI ***by default***<br />
<blockquote>Print True Or False And False<br /> Print (True Or False) And False</blockquote>
</blockquote>
<br /> <strong><br /></strong> <br />
<blockquote>+PRI</blockquote>
<blockquote>
<blockquote>And has priority over Or</blockquote>
</blockquote>
<blockquote>
<blockquote><br /> Print True Or False And False<br /> Print True Or (False And False)</blockquote>
</blockquote>
<br /> <br /> <strong>REC</strong><br /> <br /> <br />
<blockquote>-REC<br /> <br /> <br />
<blockquote>300 limit for recursion for functions (if we strart m2000.exe from any other but the m2000.exe, we have to use Set Switches "-REC", because execution stack maybe has small size)</blockquote>
</blockquote>
<blockquote>+REC<br /> <br />
<blockquote>3270 limit for recursion for functions ***by default** (if we start m2000.dll from m2000.exe)</blockquote>
</blockquote>
<br /> <br /> <strong>FOR</strong><br /> <br /> <br />
<blockquote>\\ only for current running interpreter<br /> <br /> <br /> -FOR<br /> <br />
<blockquote>using For loop as normal in M2000, always execution of block, using from step the absolute value, if starting and ending number are different, or using normal value if starting and ending number are equal (to compute the final value for control variable)</blockquote>
</blockquote>
<br /> <br />
<blockquote>+FOR<br /> <br />
<blockquote>using normal sign step, and if sign of (ending point- starting point) isn't equal to step sign then we get no execution of for loop.</blockquote>
</blockquote>
<br /> <br /> <strong>DIM</strong><br /> <br /> <br />
<blockquote>\\ only for current running interpreter<br /> <br /> <br /> -DIM<br />
<blockquote>normal a Dim A(4) has 4 items (0 to 3 or 1 to 4 depends of Base, by default is 0 to 3)</blockquote>
<br /> +DIM<br />
<blockquote><br /> if base 0 then we get for dimension items&gt;0 one more, so a Dim A(4) has items from 0 to 4, so Len(A())=5<br /> <br /> <br /> Also these arrays expands from last dimension (right one, but normal is from left one, or using Dim Ole make it from right one).</blockquote>
</blockquote>
<br /> <strong>SEC</strong><br />
<blockquote><br /> -SEC<br />
<blockquote>Using interpreter as for version 8 and before. There are some specific conditions, name conflicts ,that we get wrong results, vary rare, so we use secure version, which changes internal names for modules and functions and there is no way to get conflict.</blockquote>
<br /> +SEC<br />
<blockquote>Use "Secure" interpreter (default)</blockquote>
</blockquote>
</div>
</div>
</div>