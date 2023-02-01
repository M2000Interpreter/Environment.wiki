## M2000 is a Programming Language and an Environment

***

> M2000 programming language a flavor of Basic language with objects, running in a Virtual Environment, a program which execute commands and programs written for this. The main goal in M2000 is for a pupil to use the Environment for Graphics, Files, Databases, Multimedia. The language has a minimalist environment where the pupil can practice like playing a game. The idea is to emphasize the scope of a computer by involving the pupil or user to act as the programmer with it, expressing ideas and exploring correctness of them. There is no scope for learning algorithmic but the use is allowed. M2000 is not a tool for heavy calculations, or heavy programming stuff of things, it is not a language for production. M2000 is an interpreter and allow some simplifications for helping not for disturbing or shocking the pupil with overdose of libraries and version systems.
M2000 is a try and proposal for this kind of software. You are welcome to get the idea and improve it. I would like to see something better. Maybe already exist such a nice software, and maybe there are a few differences. So a study for language aspects is always preferable for developers. So this is the second use for M2000, a point to study.

### Dual Vocabulary and basics about structure

> M2000 has Greek and English commands. Save and Load UTF-8 text files with extension .gsb and can be scrambled by default key or by user key. There is no compiled version. A file may have one of function, module, class and some or no inline commands. A program run by calling a module by name. We can load temporary code selecting specific set of functions and modules (maybe with same names). We can load bitmaps and we can play music writing scores in background. Code has a minimal structure and some commands may have variants. 
> 
> The motto for M2000 is "think and find", think and find the proper command, or a way to use more commands. It is a mental exercise. 

### Language

**Identifiers**

> Variable names must have a letter (any letter from Unicode) first and then may have  "_" and ".", "[" (if it is start symbol), "]" (if the start symbol is "[") inside, numbers and any character. Characters (suffixes)  "%" "$" "(" "%(" "$(" can be used as the last one to indicate Integer Variable, String Variable, Array, Integer Array, String Array, and from version 12, a[123] and a[12][13] are for new type of arrays. String variables/functions may have or not suffix $ (Version 12). 

**Basic data types**

> Data value types for variables: Double, Single, Currency, Decimal, Long Long (64bit), Long (32bit), Integer (16bit), Boolean, String, Object, Variant (can be anything). Integer Type Variables (using suffix %) may have any numeric type value and Interpreter perform a rounding to .5  (School Rounding) when store a value, so a 1.5 became 2 and a -1.5 became -2.

**Default Literal Numeric Type**

> Division 5/2 return 2.5. By default 5 and 3 are double values. There is a Div operator to perform integer division. So 5 div 2 return 2, and 5 div 1.5 return 3, also double type values.

**Strings**

> Strings are BSTR strings, can be very large, and may have binary data, may have one byte per character or two bytes, depends of how we write/read them. Normally we use UTF16-LE, to read/write them, using INPUT/PRINT statements. Function Len used for objects too (where a count/length property/method exist)

      a$=str$("alfa")
      print len(a$)=2  ' 2 words
      a$=str$("alf")
      print len(a$)=1.5  ' one and a half words


### Objects in M2000

**Document**

> Document (a string in paragraphs). Statement Document upgrade a string to document object. Use only variables with suffix $ for this type of objects. Also we can upgrade specific item in an array (variant type) with suffix $ on name. The operator = append to document. There are many statements to insert lines, to find strings, to do load/save/merge documents. See help Documents  (from the internal help system on M2000 Environment)

     Dim a$(10)
     Document a$(3)
     a$(3)="alfa"
     a$(3)="..."
     ? a$(3)="alfa..."

**Structures and Buffers**

> Buffer is a memory area linked to an object. So we can pass this object among this memory area.

     buffer clear alfa as byte*100
     return alfa, 0:=0xAA, 3:=0xBB
     print eval(alfa,0)=0xAA
     print eval(alfa,0 as long)=0xBB0000AA
     ' 0xBB0000AA  is unsigned value (type currency), 0xBB0000AA& is the signed one (type long)
     a=eval$(alfa) ' copy as string
     print len(a), asc(mid$(a, 1 as byte))=0xAA, asc(mid$(a, 4 as byte))=0xBB

> Structures (with unions). This used with buffers.

    structure stringA {
        str as integer*20
    }
    structure beta {
        alfa as byte
        align1 as byte*3
        kappa as long*20
        nameA as stringA*10
        kappa2 as double
    }
    buffer clear alfa as beta*100
    return alfa, 3!nameA:=Field$("Hello There", 20)
    return alfa, 3*len(beta)+beta("nameA")+2!:="***"
    print eval$(alfa,3!nameA, 10)="H***o"

**Auto Arrays**

> Auto arrays are like tuples so A=(1,2,3,4) and B=("a",1,"b",2). They have inner functions, for sum, max, min, slice, filter, pos, val, rev, map and fold, using through container (a pointer to them, in a variable or an array or as return from a function): 

      B=("a",1,"b",2) : Print  B#Max$()="b", B#Max()=2

> We can alter a value or more in one statement using Return B, 0:="aa",2:="bb"
> 
> A (,) is an empty auto array, a (1,) is one item auto array.

      A=(1,2,3,4)
      A+=10
      Print A  ' 11 12 13 14

> Tuple may link to normal array interface using a Link statement
      link a to a()
      print a(0)=11
      dim a(8)  ' redim preserving values, so we add 4 items (with empty values)
      stock a(0) keep 4, a(4)  ' copy from a(0) to a(4)  4 items
      print a ' 11 12 13 14 11 12 13 14
      a(0)=100
      print a#max()=100, a()#max()=100  ' True True
> 
> To insert an item in an array, we have to use dim to add items and move items using a stock statement. We can use Stack objects which are linked lists, so we can insert items without moving items.

      a=(1,2,3)  ' continue the example before
      print a()   ' 1 2 3   a() is a reference to a, and can't change reference.
      append a, ("a","b", ("a1", "a2"))
      print a#val(5)#val$(1)="a2"
      return a#val(5), 1:="a2new"
      print a#val(5)#val$(1)="a2new"
      print a(3)="a"  ' version 12 a() return string too
      a(3)+="..." ' version 12
      print "a..."=a(3) and a(3)="a..." ' version 12
      print a(3) ~ "a*"     ' version 12

> We can link to a a string type array, to get the proper interface

      link a to a$()
      print a$(5)(1)="a2new"

> We can get a pointer from a#val(5)

      b=a(5)  ' or b=a#val(5)
      link b to b$()
      b$(1)="erased"
      print a#val(5)#val$(1)="erased"

**Constants**

> Constants are objects in M2000 which return values, but can't assign value (no operator work on it for changing value).
> 
> We can define constants (local and global constants), and we can define its type also. Write this example in a module, so from CLI write Edit a and press enter, then copy these lines, and press Esc. Now type a and press enter to execute module a.

      const alfa as single=1.45
      print type$(alfa)="Constant"
      global a1=alfa
      print type$(a1)="Single"
      set a1=a1**2     ' in a module a1 type stay as is, in CLI a1 change to double, set send to CLI this line of code
      print type$(a1)="Double"
      global a2=alfa
      print type$(a2)="Single"
      a2<=a2^2      ' ^ or ** for power,  <= to assign value to global, else we get a new local variable
      print type$(a2)="Single"

> We can use a global constant by using this (assuming we have before this: global const globalOne=100)

      global const globalOne=100
      
      module Inner {
            const globalOne  ' if we comment this line we get 600
            try {
                  globalOne = 500  ' always Interpreter prefer to make local variables
            }
            print  globalOne
      }
      Inner


**Numeric Enumarates**

> We can define enumerations, defining a type and members. The type can be used for type checking for arguments. Version 12 allow different numeric types.

      Enum Numbers {zero, one, two, three, five}
      a=zero  ' define a as Numbers with value zero
      a=one + two
      Print Eval$(a) ="five", a=5, a=five
      Try {
            a=a+a
      }
      Print Error$  ' Wrong type, there is no 10 in Numbers 

> Mixed numeric type constants (suffix # for currency, suffix && for long long)

      Enum Numbers2 {constA=123456789123.4567#, constB=0x7FFF_FFFF_FFFF_FFFF&&}
      z=constA
      Print type$(z)="Numbers2", z=123456789123.4567#
      currency k=constA
      Print type$(k)="Currency"
      zz=ConstB
      Print type$(zz)="Numbers2", zz
      long long kk=ConstB
      Print type$(kk)="Long Long", kk


**String Enumaretions**

> Version 12, Interpreter, can define string enumerates.

      Enum NumberNames {zero="Μηδέν", one="Ένα", two="Δύο", three="Τρία", five="Πέντε"}
      value1=zero
      Print value1="Μηδέν", len(value1)=0, value1=zero, type$(value1)="NumberNames"
      value1++
      Print value1="Ένα", len(value1)=1, value1=one, type$(value1)="NumberNames"
      value1="Τρία" ' place a literal and Interpreter check if it is a valid value and pick the one from enum
      Print value1="Τρία", len(value1)=3, value1=three, type$(value1)="NumberNames"

**Inventories**

> Inventories are lists with keys or keys and values. keys can be number (any type) or strings. Values can be any type, including arrays, pointer to arrays, inventories, stacks. They have fast append, delete, find, but order isn't preserved. We can sort using text or numeric (text and numbers inside text as numbers). There is a variant as Inventory Queue which get double keys, preserve order, preserve order in sort, but we can delete only from the end, and we find always the first from the end when two keys are same. (also Queue used for literals of inventory queue, like List for list for the standard inventories)

      Inventory Old ="ten":=10,"twenty":=20
      // using literal form to place a list
      AnyData=List:= 1:="One","2":=2, "arr":=(1,"2",3), 100:=Old
      Print AnyData$(1)="One", AnyData$("1")="One"
      Print AnyData(2)=2, AnyData("2")=2
      Print Array(AnyData("arr"),0)=1, Array$(AnyData("arr"),1)="2"
      Print Array(AnyData("arr"),1)="2" ' this works from Version 12
      AnyData("arr")(1)="OK"
      Print Array(AnyData("arr"),1)="OK"
      Print AnyData("arr")(1)="OK"
      Print AnyData(100)("ten")=10
      Print Len(AnyData)=4, Type$(AnyData)="Inventory"

> We can Append values using Append, and we can change values using Return. So Return Old, "ten":=10@ change the value to 10 decimal (from 10 double), or Return Anydata, "2":=Anydata("2")+1 increment "2" element by one.
> 
> Variables with Inventories are pointers to Inventories. So if A=AnyData, then A=Old just make A to point to Old. If no pointer point to an inventory then this erased. The same hold for auto arrays, and pointers to arrays, and for pointers to stacks (type of stack). Inventories, Arrays, Stacks are the data containers.

**Arrays**

> Arrays may have one of two interfaces. A normal array defined with DIM statement, with a name with Parentheses. So **Dim A(1 to 10)** make an array with 10 item of empty type (can be used as Zero, double type also).  A p=A() make p a pointer to A(). A pointer may change what points, so a **p=(1,2,3)** make p to point to an auto array. The interface has to do with operators. A p++ add one to all items in array if they are numeric. A A(1)++ add one only to item 1. Also we can pass by reference an item of an array with parenthesis, using internal a copy in-copy out mechanism (copy to a temp variable, make a reference to this variable, then at the exit copy from temp variable to array item - if exist else we get an error).
> 
> Arrays can freely redim (with preserve) and change dimensions too. We can use negative numbers for indexes. A Dim A(10) make a 10 element array with the current base (0 is the default base). A Dim Base 1, A(10) make only for A() the base to 1. A Dim A(2 to 11) make a 10 element array from 2. Array dimensions can be up to 10. For each dimension we can define specific base (using the start number to end number syntax).
> 
> A A()=B() (we have to make A() and B() before) is a copy. A A()=p is a copy too (when p is a pointer to array). A p=A() just make p to point to A(). We can use Link p to NewName() so p and NewName() are the two interfaces for the same array (NewName() is just a reference to p,and cannot change to reference to anything else, so a change to value of NewName() as array refelect p also).
> 
> We can use CAR(), CDR() and CONS() on arrays, to get the first element as one item array, all except first and we can combine a list of arrays.

**Array Types**

> From version 12 we can define types (with overflow control):

      dim alfa(10) as long long=100, beta(1 to 4, -2 to 2) as string="ok"
      alfa(3)++
      print alfa(3), type$(alfa(3))="Long Long"
      beta(1, -2)+="..."
      print beta(1, -2), type$(beta(1, -2))="String"

**Array Variables - New type from version 12**

> Using name of type before identifier we can define variables (or change to that type if variable exist), and we can make one or two dimension arrays. These arrays are not flat, the two dimension is an array of array. Each row can be expanded as we wish. We can't reduce it. Start from 0 always, and a definition of a[5] make 6 items. Without using object we can't alter the object type for m(pointers for lists/stacks/mArrays are the same type internal as data containers).

      long a=100,b,c, d[99]  ' has 100 long values
      print a=100, type$(a)="Long"
      object m=d
      print len(m)=100, type$(m)="RefArray"
      object m=(1,2,3,4,5)
      print len(m)=5, type$(m)="mArray"
      double a  ' we can change the type from here
      print a=100, type$(a)="Double"

> An example for arrays:

      long long a[10]=100
      string b[3][4]="ok"
      a[2]++
      print a[2], type$(a[2])="Long Long"
      b[0][0]+="..."
      print b[0][0], type$(b[0][0])="String"

> Auto adjust for sizes and dimensions.

      Integer delta[0]  ' has one item of integer 16bit
      delta[10]=40 ' 40 is double and converted to integer, also we have now 11 items
      ' now we adjust array to two dimensions:
      ' the first placed at row 0
      
      delta[3][100]=100
      print delta[0][10]=40
      print Len(delta)=4
      print Len(delta[0])=11
      print Len(delta[1])=0
      print Len(delta[2])=0
      print Len(delta[3])=101
      delta[3][100]+=500
      print delta[3][100]=600

> The delta is a pointer to this type of array. the delta[] is a pointer of a copy.

**Stacks**

> Stacks are objects too, with variables as pointers to stacks. We can push to top (using stack as LIFO), using Push or use Data to append to the end (using stack as FIFO). We can do the both. We can shift items, or shift back, one ore more, as is or in reverse. We can drop from top, we can make copies, we can cut some from top or from bottom to an new stack. We can use index number (one based) to address items. We can use Return to return values to specific items (same statement used for Arrays and Inventories, and some other objects).

      a=stack:=1,"a",2,"b"

> We can change current stack to an object stack for a block of code (at the exit current stack get the old one). Current stack isn't an return stack, is always a stack which we can pass values in calls or immediate. A module call another module passing own stack but a function in an expression use always new stack (with values of arguments, or an empty stack). For this example use a module, say a, using edit a, press enter, copy these lines, press Esc and write a and press enter.

      a=stack:=1,"a",2,"b"
      print len(a)=4
      stack a {
            read a1, a2$  ' read top two values
            print a1=1, a2$="a"
            data a1, a2$  ' append two values to bottom of stack
      }
      print a  ' 2 b 1 a
      stack a {shift 1, -stack.size}  ' rotate items
      print a  ' a 1 b 2
      stack a {Push 0 :Data "c" } ' add 0 as top item, "c" as bottom item
      print a  ' 0 a 1 b 2 c
      b=stack up a, 2     ' split a  2 items to b, b is a new stack object
      print b  ' 0 a
      print a ' 1 b 2 c
      c=stack down a, 3   ' split a from 3rd to c
      print a ' 1 b
      print c ' 2 c
      return a,1:=stackitem(a,1)+1, 2:=stackitem$(a,2)+" new"
      print a ' 2 b new
      d=(b,a, c)  ' stack objects can in any container and in group objects 
      Print stackitem(d#val(0), 1)=0 ' true
      stack d#val(1) {
            stack   ' display stack    2 "b new"
      }
      dim g()  
      g()=array(a)  'move itemts to  an array
      print g(0)=2, len(a)=0, len(d#val(1))=0
      print a is d#val(1)   ' true, they have the same pointer.


**Events**

> Events are objects with a list of functions to call as a variable, we can add new or we can drop functions. We have to define the signature, for the type of variable (not the type of value of variable), and if it passed by value or by reference (we have to use & before name to indicate by reference pass)

	event beta {
		read k, &times
		function {
			print "default call, value ="; k
			times++
		}
	}
	counter=0
	call event beta, 100, &counter
	print counter=1
	function delta {
		read x, &y
		print "from delta, value=";x**2
		y+=2
	}
	event beta new &delta()
	call event beta, 100, &counter
	print counter=4
	event beta hold
	call event beta, 100, &counter   ' nothing happen
	print counter=4 
	event beta drop &delta()
	event beta release
	call event beta, 100, &counter  'only default call
	print counter=5

**Lambda**

> A Lambda Function is a first citizen (high order function) and can be used as returned value or we can assign another lambda function. In a assign to lambda we get a copy of it. Variables with Lambda functions are not pointers to objects, they are the objects. (A variable which hold a unique object). We can make references but these refer to original variables so a change of value, say we assign an new function means we assign to the original one.

      Module StepByStep {
            Function PermutationStep (a) {
                  c1=lambda (&f, a) ->{
                        =car(a)
                        f=true
                  }
                  m=len(a)
                  c=c1
                  while m>1 {
                        c1=lambda c2=c,p, m=(,) (&f, a) ->{
                              if len(m)=0 then m=a
                              =cons(car(m),c2(&f, cdr(m)))
                              if f then f=false:p++:  m=cons(cdr(m), car(m)) : if p=len(m) then p=0 : m=(,):: f=true
                        }
                        c=c1  
                        m--    
                  }
                  =lambda c, a (&f) -> {
                        =c(&f, a)
                  }
            }
            k=false
            StepA=PermutationStep((1,2,3,4))
            while not k {
                       Print StepA(&k) 
            }
            k=false
            StepA=PermutationStep((100,200,300))
            while not k {
                       Print StepA(&k) 
            }
            k=false
            StepA=PermutationStep(("A", "B", "C", "D"))
            while not k {
                       Print StepA(&k) 
            }
            k=false
            StepA=PermutationStep(("DOG", "CAT", "BAT"))
            while not k {
                       Print StepA(&k) 
            }      
      }
      StepByStep

> Another example using Class Quick and a member of that class as lambda function

	Module Universal_QuickSort {
		const yellow=14, cyan=11
		Class Quick {
		Private:
			module quicksort (&a()) {
				do If Stackitem()>=Stackitem(2) Then Drop 2:if  empty then exit else continue
					over 2,2
					Read p, r : i = p-1 : x=a(r)
					For j=p to r-1:If .LE(a(j), x) Then i++:Swap a(i),a(j) //: print "Swap",
					Next j : Swap a(i+1), a(r) :  Push  i+2, i:shift 3 //: print "Swap": print a()
				always
			}
		Public:
			// a and b can be strings or numbers
			LE=Lambda (a, b)->a<=b
			// this is final, we can't change it
			Function Final Sort(&a(), a_min, a_max){
				stack new {
					.quicksort &a(), a_min, a_max
				}
			}
		}
		print("Numeric Sort")
		Quick=Quick()
		Dim a(10)<<Random(50, 100)
		print "", a()#str$(", ")
		Call Quick.Sort(&a(), 0, Len(a())-1)
		result()
		print "", a()#str$(", ")
		print("OIDS, object identifiers SORT")
		Quick=Quick()
		integer i
		Stack New {
			Data "1.3.6.1.4.1.11.2.17.19.3.4.0.4" , "1.3.6.1.4.1.11.2.17.19.3.4.0.1"
			Data "1.3.6.1.4.1.11150.3.4.0.1", "1.3.6.1.4.1.11150.3.4.0"
			Data "1.3.6.1.4.1.11.2.17.19.3.4.0.10", "1.3.6.1.4.1.11.2.17.5.2.0.79"
			Dim arr(0 to Stack.Size-1)
			While not Empty
				arr(i)=piece$(letter$, ".")
				i++
			End While
		}
		/ change comparison function
		// Version 12 can make comparisons with strings in a() and b()
		// a and b are pointer to array
		// so we link to a() and b()
		// if we use (a(), b()) we get copies of whatever array have in stack
		// so here we don't want copies.
		// We can use until Val(a(i))<>Val(b(i)) if numbers may have leading zeroes
		Quick.LE=lambda (a as array, b as array)->{
			Link a, b to a(), b()
			long i, k=min.data(len(a), len(b))-1
			
			do i++:if i>k then exit
			when a(i)=b(i)
			If i>=len(b) Then =i>=len(a):Exit
			If i>=len(a) Then =true:Exit
			=Val(a(i))<=Val(b(i))
		}
		For i=0 to len(arr())-1
			print "", arr(i)#str$(".")
		Next
		result()
		Call Quick.Sort(&arr(), 0, Len(arr())-1)
		For i=0 to len(arr())-1
			print "", arr(i)#str$(".")
		Next
		print("String Sort")
		Quick=Quick()
		Dim a$()
		a$()=("one","two", "three","four", "five")
		print "", a$()
		Call Quick.Sort(&a$(), 0, Len(a$())-1)
		result()
		print "", a$()
		Enum Language {English=0, Greek}
		Enum(English)
		Enum(Greek)
		italic:print : print "press any key":italic
		push key$:drop
		end
		sub Enum(a)
			if a=English then
				print("Sort string enumarates (english version)")
				Local num: Enum num {one="one",two="two", three="three",four="four", five="five"}
			else
				print("Sort string enumarates (greek version)")
				Local num: Enum num {one="ένα",two="δύο", three="τρία",four="τέσσερα", five="πέντε"}
			end if
			Local a()
			a()=(five, three, one, two, four)
			local Quick=Quick()
			Quick.LE=lambda (a, b)->len(a)<len(b)
			print "", a()#str$(", ")
			Call Quick.Sort(&a(), 0, Len(a$())-1)
			result()
			print "", a()#str$(", ")
		end sub
		sub print(a$)
			print:bold:Pen yellow {print a$}:bold: print
		end sub
		sub result()
			print:bold:Pen cyan {print "Result:"}:bold
		end sub
	}
	const white=15, black=0, tabwidth=6, formatprint$=""
	Cls black
	Back {Cls black}
	Bold 0
	Pen white
	form 68, 56
	Print $(formatprint$,tabwidth)
	Double: Bold
	Print "Universal QuickSort"
	Normal: Bold
	Print
	Universal_QuickSort
	



**Group - User defined Object**

> Groups objects are groups of members, and each member can be anything from above, including other groups, properties, operators, and three specific members: a remove member, a value member and a set member. Groups are value types and we can use Class which are functions which may have a specific constructor, and some members only to be a part for the initial object before the object returned by the class function. Members can be private, public or class (can't copied). We can use pointers to groups, as extra. Except of using Event members to fire events, we can use light events when defined named groups WithEvents. These events have no signature and called with the same scope from where the group defined, using static functions. Event variables hold references to functions so this list can be changed dynamically.

    class Shape {
    private:
        super.X, super.Y
        Function super.toString$(a=10) {
            ="Shape(" + str$(.super.X,"") + ", " + str$(.super.Y,"") + ")"
        }
    public:
           Module final setPosition (px, py) {
               .super.X <= px
               .super.Y <= py
           }
            Function toString$() {
            =.super.toString$()
        }
    }
    class MoveShape {
          Module MoveRelative(xr, yr) {
                .super.X+=xr
                .super.Y+=yr
          }
    }
    class Circle as MoveShape as Shape {
    private:
        radius
    public:
        Module setRadius (r) {
            .radius <= r
        }
        Function toString$() {
            = .super.toString$() + ": Circle(" + str$(.radius,"") + ")"
        }
    }
    
    class Rectangle as MoveShape  as Shape {
    private:
        height, width
    public:
          Module MoveLeftSide (p as *Rectangle) {
          \\ for same type objects private members are like public
               for This, p {
                   .super.X<=..super.X+..width
                   .super.Y<=..super.Y
               }
          }
        module setDimensions (h,w) {
            .height <= h
            .width <= w
        }
        Function toString$() {
           = .super.toString$() + ": Rectangle(" + str$(.height,"") + " x " + str$(.width,"") + ")"
        }
    }
    c =Circle()
    r = Rectangle()
    
    r.setPosition 1, 2
    r.setDimensions 50, 50
    c.setPosition 3, 4
    c.setRadius 10
    Print r.tostring$()
    Print c.tostring$()
    r.MoveRelative 100,100
    c.MoveRelative -50,-50
    Print r.tostring$()
    Print c.tostring$()
    
    Report  {
    	wokring with pointers like in c++
    	pointers in M2000 are objects, so null pointer (pc->0&) isn't a zero, but an empty Group (object)
    	the pointer() function without parameter reurn the Null object
    	}
    pc->circle()
    pr->rectangle()
    pr=>setPosition 1, 2
    pr=>setDimensions 50, 50
    pc=>setPosition 3, 4
    pc=>setRadius 10
    Print pr=>tostring$()
    Print pc=>tostring$()
    
    For pr, pc {
    	.MoveRelative 100,100
    	..MoveRelative -50,-50
    	Print .tostring$()
    	Print ..tostring$()
    }
    pr2->rectangle()
    pr2=>SetDimensions 30, 30
    pr2=>MoveLeftSide pr
    Print pr2=>toString$()
    pr2=pointer()
    Print pr2 is type Null  ' return true

> We can define groups to return a value or and set a value, or we can define operators so with either plan we can use them in expressions. A group which return a string has to defined with a $ in name, and interpreter make another without it to access other members (we can't use two times $ in an identifier)



**SuperClass**

> A Superclass is a group which may have unique members, and when defined keep all members private. When we make a new variable using superclass we make a new group with same members like the superclass except those which are defined as unique, plus a pointer to superclass. So from this group and other defined from same superclass we can access the SuperClass object and all unique and public members. Inner groups of a group may have a superclass or not, so maybe a group have more than one super class. Using SuperClass is not for inheritance purpose, but for making some groups to access common properties and methods. A Superclass can't have a Superclass.


**Inheritance**

> When in a named group assign another group then we get a merge of them. Common members change value, and new members added. We can assign an inner group with another group and get that group with new members too. We can define some modules/functions as final so from merge these didn't change. Using another merge we get multiple inheritance. We can also use SuperClass if we want to have access to unique members of Superclass. A merge always set the merging Superclass to the final group. We may have two or more identical but with different state superclass, using only unique members, and we can change the superclass of a group to access the state we prefer.
>
> Using Class definitions we make automatic insertion of a type: label in the code of group definition, which provide type. Using Class name as name2 [as name3] { } we make definitions from base definitions so we get a final object which is all the types from previous. We can defined final functions/modules so the new class can't alter the base class function.
>
> Types used to restrict input. Also a private member from object a which is same type of b, can be accessed through a function/module of b if we pass the object a as argument to that function/module.

    class alfa {
    private:
        k=100
    public:
        function getK {=.k}
        module setK (.k) {}
        module alterOtherK (z as *alfa) {
            z=>k++
        }
    class:
        module alfa (.k) {
        }
    }
    a->alfa(1234)
    b->alfa(567)
    print a=>getK()=1234
    b=>alterOtherK a
    print a=>getK()=1235

> Using operator With we can merge two objects, to a new one, and the final object has the types from the other two (or more if we place a with b with c (where a, b, c are groups). So this is another type of inheritance, without using classes, but real objects.


**Modules, Functions, Subs**

> A module is the basic type like a procedure. We can change definition dynamic. A module make a namespace, and may have other modules, functions, subs. We can't call something outside this module, except it is a global one. Also we can't call something inner in inner modules/functions. We call a module using its name only, passing parameters by value, or by name, or by reference. We can't call its name from inside, because this name is not an inner name. For recursion we have to use Call. Also modules can be called using CALL

      Module Alfa {
            Read x=10, y=20
            Print x*y
      }
      Alfa     ' 200
      Alfa %y=100   '1000
      Alfa 1, 2 '2
      Alfa ,30 '300

> We can specify types with starting value, and these can be optional:

      Module Alfa (x as long=10, y  as double=20) {
            Print x*y
      }

> Or We can specify types without be optional, space between name and open parenthesis can be removed:

      Module Alfa(x as long, y  as double) {
            Print x*y
      }

> Or without types (infer from the call):

      Module Alfa(x, y) {
            Print x*y
      }


> A parameter variable must get a value otherwise we get an error. We can read arguments in steps:

      Module Alfa {
            Read x
            if x>10 Then {Read y,z=3} Else Read z, y=3
            Print x*y-x*z
      }
      Alfa 5,2,3   ' 5
      Alfa 15,2,3 ' -15
      Alfa 5,2  ' - 4   last is optional, maybe is z or y
      Alfa 15,2 '-15

> When we call a module we pass a stack of values. We read values from that stack to arguments. We can pass back values too.

      Module Add(x, y) {
                  Push x+y
      }
      Add 2,3
      Print Number=5
      Add 3,4
      Read X : Print X=7

> Stack of values passed as is (with parameters from call as the top items). Interpreter didn't check the types and the number of values before call. Checking always done in the Read statement. A Module Alfa(x,y) {} is a Module Alfa {Read x,y}
>
> A function is like a module, and can be used in expressions or using CALL like modules. When we use CALL a non zero return value raise error. We can avoid this using CALL VOID to drop any value before the error checking. Functions are two types, the standard and the lambda. The lambda function has a function and a list of closures. Closures are copies of variables/arrays, and have scope only to the function, and all recursive calls of it.

      Function I_have_value(x) {
            =x**2
      }
      Function Use_me_as_a_module(x) {
            Print x
      }
      Print I_have_value(I_have_value(3))=81
      Call Use_me_as_a_module(4)
      Module ByRef(&a()) {
            Print a(a(3))
      }
      ByRef &I_have_value()  ' 81
      z=10
      \\ closure is a copy
      m=lambda z (x)-> {
            z++
            =x+z
      }
      Print m(m(3))=26, z=10
      Print m(0)=13 '  now closure z=14
      \\ m in n is a closure, a copy of m
      n=lambda m (x)->m(x)+m(x-1)
      Print n(3)=32
      Print m(0)=14 ' now closure z=15
      ByRef &m()
      Print m(0)=17

> Functions have own stack of values, except for the first call (when we use CALL)

**subs/simple functions**

> A Sub is a part of a module/function and have same scope from the caller module/function. So from a sub we can use any identifier of module. We can define local variables to shadow same identifiers using Local. All subs have to be at the end of the code of module/function, or in the code from the top module (the global one) which the source belong (here function put5 get the sub from the caller site, because caller and function are from same text:

      Function put5(x, a) {
            if x>0 then Data a : call put5(x-1, a)
            PrintStackNumbers()
      }
      Call put5(4, 100)
      Function put5(x, a) {
            if x>0 then Data a : Push a, x-1 :restart
            PrintStackNumbers()
      }      
      Call put5(4, 101)
      Sub PrintStackNumbers()
            While Not Empty { Print Number}
      End Sub

> Functions can change definition. Subs can't change.

    Module FastM2000 {
          plaintext$="TOBEORNOTTOBEORTOBEORNOT"
          Function encodeLZW$(i$) {
                Def long c, d, i, l, o$, w$
                Inventory dict
                For i = 0 to 255 {Append dict , Chr$(i):=i}
                l = i
                i = 1
                w$ = LEFT$(i$,1)
                Repeat
                      d = 0
                      Repeat
                            c = d
                            IF i > Len(i$) Then Exit
                            if exist(dict, w$) Then d=eval(dict) Else Append dict, w$:=l: Exit
                            if d<l Then i += 1 : w$ += Mid$(i$, i, 1)  
                      Until d >= l
                      l += 1 : w$ = Right$(w$, 1)
                      o$ += Chr$(c Mod 256) + Chr$(c div 256)
                Until i > Len(i$)
                = o$
          }
          encodeLZW$ = encodeLZW$(plaintext$)
          
          Document Doc$={ Lempel-Ziv-Welch (LZW) compression
          }
          For i = 1 to Len(encodeLZW$) STEP 2
                  Doc$= Str$(Asc(Mid$(encodeLZW$,i)) + 256*Asc(Mid$(encodeLZW$,i+1)))
          Next i
          insert to 2,1  Doc$=""  ' remove first space
          
          Doc$={
          }+"Compression ration:"+str$((len(encodeLZW$) div 2)/len(plaintext$)*100, " ##")+{%
          }
          Function decodeLZW$(i$) {
                Def c, i, l, o$, t$, w$
                Inventory Dict
                For i = 0 to 255 {Append dict , i:=chr$(i)}
                l = i
                c = Asc(i$) + 256*Asc(Mid$(i$,2))
                w$ = dict$(c)
                o$ = w$
                IF Len(i$) < 4 Then = o$
                For i = 3 to Len(i$) STEP 2
                      c = Asc(Mid$(i$,i)) + 256*Asc(Mid$(i$,i+1))
                      IF c < l Then t$ = dict$(c) Else t$ = w$ + LEFT$(w$,1)
                      o$ += t$
                      Append dict, l:=w$ + LEFT$(t$,1)
                      l += 1 : w$ = t$
                Next
                = o$
          }
          Doc$=decodeLZW$(encodeLZW$)+{
          }
          Clipboard Doc$
          Report Doc$
    }
    FastM2000
      
> Simple functions are like subs, but called from expressions using @ (we can't use a name which already used from Interpreter like abs(), we can do that with normal functions, so always @abs() is the internal function, and abs() maybe not internal, but programmed for the specific module/function - which have own namespace - a scope site)

    Print @simple(6)=720, @simple(10)=3628800
    
    function simple(z as long long)
        if z<2 then =1&&:exit function
        =z*@simple(z-1)
    end function

**Threads**

> We can make threads in modules/functions to run at some interval. These threads erased at the exit of the module/function. There are two plans, the sequential plan and the concurrent plan, to choose before we use them (by default the sequential plan is chosen). Threads share same scope of module, but have own stack of values and static variables. Each thread has a number and using this number we can hold, set interval, erase or execute statements out of order (using stack and static variables). Threads can be run while user forms and controls send events. A thread run in own execution object, but is not running in a real process thread. All threads are managed from an internal task manager, in M2000 Environment. Threads can call subs too.

**Global vs Local Variables**

> M2000 is both a dynamic and static scope language. Local variables have precedence from global variables. To assign a new value to a global value, in a module or a function, we have to use <=, because = make a local one.

      Global a=10
      Function Global G(b) {
          =b+a
      }
      Function X(a) {
          a+=100
          =G(a)
      }
      Function X1(b) {
          Global a=20
          =G(b)
      }
      Function X2(b, &a()) {
          Global a=20
          =a(b)
      }
      Print X(3)=113
      Print X1(3)=23
      Print X2(3,&X())=123
      Print a=10

> we can use the new way of definitions from Version 12
      global integer a, b, c
      local string k="ok", z="yes", kz[100]="multiple"
      list ' to show what you define

**Static Variables**

> We can make simple variables as static to current execution object (not arrays or objects). That means if a module is a global one and can be called from two different execution objects then for each caller we get unique set of static variables. Static variables initialized using a Static statement, which skip initialization if static variable exist. We can use Clear from the Caller before the call to clear all static variables for all modules/functions which at that moment this module call. So the static variables may initialized again. We can pass by reference a static variable (using a copy in copy out method, same with array items).
      
**Type Inference**

>10 is a double, 10~ is a single, 10@ is a decimal, 10# is a currency, 10& is a long, 10% is an integer, 10&& is a long long. When we define a variable by assigning a value get the type also. A local variable can't change type, except is defined as variant:

    variant a
    a="ok"
    print a="ok"
    a=500
    print a=500
    print "("+a+")"="(500)"

> The last line show that interpreter prefers strings, so a, which have a number, converted to string. Here we make z from a string value 100mm

    z=100+"mm"
    print type$(z)="String"

> Difference in Expression Evaluation using strings in a variant (or any variable which haven't suffix $).

    variant a="100"
    print a+"mm"="100mm" ' we get true (a+"mm" first give "100mm")
    a=100
    k=a+"mm"="100mm" ' this is different because a is numeric value: a+("mm"="100mm") => a+0 => return value of a
    print k=100
    s$="100"
    print s$+"mm"="100mm" 'return True. Here evaluator expect always string (or null string) from s$

**Arrays Of Groups**

> We can make arrays initializing with a group value by using a named group or a class function. These arrays make common functions and modules of group, and these members can't be change (only temporary). Normally using groups in arrays or other containers save not only the data but the code also.


**COM Object**

> Internal Gui Forms and Controls. We can make arrays of Forms and Arrays of Controls. Events from GUI change signature depending of the object, if it is a member of a control's array, an a member of a form's array.

      Declare alfa form
      With alfa,"sizable", true, "visible" as visible, "left" as mleft, "top" as mtop
      Method alfa, "show"      ' we leave on parameter so it is 0, means non modal
      Function alfa.click() {
            Print "You click me"
      }
      while visible {
            Print  mleft, mtop
            refresh
            if keypress(32) then mtop=0
      }
      Declare alfa Nothing



> External COM (we can declare them WithEvents to use Events).
Event functions are like subs, have the same scope of the module where we defined them, but as functions they can change code.edit edied

      Module UsingStatementSpeech {
            Volume 100
            Speech "This is an example of speech synthesis."
      }
      UsingStatementSpeech
      Module UsingEvents {
            Declare WithEvents sp "SAPI.SpVoice"
            That$="This is an example of speech synthesis."
            EndStream=False
            Function sp_Word {
                  ' we use Read new to make new variabes, because this function executed like code in module
                  ' so the scope here is the same as the scope of UsingEvents, so we can use That$
                  Read New StreamNumber, StreamPosition, CharacterPosition, Length
                  ' newer versions know if it is by reference or not, so we don't use &StreamNumber, ....
                  Rem: Print StreamNumber, StreamPosition, CharacterPosition, Length
                  Print Mid$(That$, CharacterPosition+1, Length);" ";
                  Refresh
            }
            Function sp_EndStream {
                  Print
                  Refresh
                  EndStream=True
            }
            Enum SVE {
                SVEStartInputStream = 2
                SVEEndInputStream = 4
                SVEVoiceChange = 8
                SVEBookmark = 16
                SVEWordBoundary = 32
                SVEPhoneme = 64
                SVESentenceBoundary = 128
                SVEViseme = 256
                SVEAudioLevel = 512
                SVEPrivate = 32768
                SVEAllEvents = 33790
            }
            Enum SVS {                   
                SVSFDefault = 0&
                SVSFlagsAsync = 1&
                SVSFPurgeBeforeSpeak=2&
            }            
            With sp, "EventInterests", SVEWordBoundary+SVEEndInputStream
            Method sp, "Speak", That$, SVSFlagsAsync
            While Not EndStream {Wait 10}
      }
      UsingEvents

**Syntax of M2000**

> Language use curly brackets (there are versions of control structures without using brackets), lexical and dynamic scope (through the use of Global/Local). Curly brackets used also for string literals to include multiple lines. Interpreter and syntax color of internal editor find which type is any block of curly brackets.
>
> There is no main module to execute a program. A program contain a list of modules/functions (each module may contain some other modules/functions/subs), and one statement at least to start a module. Also in a module/function we can load a library (loading in a memory cache, for reloading purposes), with modules/functions. A file may have after modules/functions statements to execute so there we write the module which we want to run. All top level modules in a file which loaded first (not inside other module) are in global scope. 
> 
> We can use numbers in lines (max 5 digits, may have leading zeroes), or labels (in clean lines without commands) like start:
> 
> Identifiers can be in any case, except those used in labels and for types (the internal types and the enumeration types).
> 
> We can use GOTO and GOSUB RETURN like in BASIC, but jumps are kept inside modules/functions. Goto also perform an exit form a loop if label is not in the loop. Numbers can be used in Then/Else clause as Goto number

      For i=1 to 10 {
            z=0
            10 Print i
            z++
            if z<5 then 10
      }

> Also there are these statements: On Goto and On Gosub

**Run a program**

> In a file (can be in UTF8, or in UTF16 LE or BE, and in Ansi) we copy this and save it as hello.gsb. So now we can execute by clicking (we have to tell to OS which program run it, so we have to find m2000.exe once)

      Module Global Hello {
            Show
            Print "Hello World"
            Wait 10000
      }
      Hello
      End

> Another way is to open the M2000.exe, then write Edit Hello, then past only one line Print "Hello World" then press Esc and write Hello to execute this module. You can use Save hello to save it. You can use New to clear loaded modules. Now you can use Load hello to load it. To produce the above program as is, we have place all lines to Hello, and then we have to save it using save hello, "Hello : End".
> 
> Also we can use Edit "hello.gsb" and place the above code or if the file exist we can apply modifications. Pressing Esc we make the save automatic. We can use Shift F12 to abort the changes.


### Environment of M2000

> There is a UserControl, in M2000 Environment, that make some nice widgets, and form the Gui of M2000. We can make any text resolution in console (is text-graphics console) with a simple command like Form 80,48 we make a 80 columns by 48 lines text (and also we can print non proportional text and proportional). All commands for text and lines can be used for printing also. All dialog forms are sizable (we can drag the right down corner and form not only resized but change size of letters too).


**Using User Forms**

> This example run a thread in the background and open three times a use form Window

    Profiler
    Thread {
    	Print format$("running in the background {0::-10}, {1:2:-10}", tick, timecount)
    	refresh  ' need to refresh manualy because console window has lost focus when form open
    } as k interval 1000/60
    Module DisplayWindow (a$){
          Declare MyForm Form
          \\ split statement from rem to see the change in form's title
          Rem With MyForm,"Title", a$
          Method MyForm,"Show",1    ' wait to close
          Print "close now"
    }
    DisplayWindow "Window 1"
    DisplayWindow "Window 2"
    DisplayWindow "Window 3"
    Thread k Erase

> Another one example which use controls

        Declare Form1 Form
        Layer Form1 { Cls 7
        	Move scale.x/2, scale.y/2
        	Pen 14 { Circle Fill 14, 100, 0.5}
        	w=scale.x
         }
        Declare Edit1 EditBox Form Form1
        Declare Text1 TextBox Form Form1
        Method Edit1, "move",1000,1000,w-2000,2000
        Method Text1, "move",1000,3600,w-2000,600
        With Edit1, "Text",{Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum
        TextBox Handle:
        Use ctrl + left or right arrow, for moving fast skipping words and spaces. You can paste text with Ctrl+V, but without merging, the old text replaced with the new one. You can't get a copy.
        }, "ScrollKeyUpDown", True
        With Text1, "MaxCharLength", 100
        Method Edit1,"TextViewOnly"
        Method Edit1, "Transparent"
        Method Edit1, "Colors", 15, 15
        Method Text1, "Transparent"
        Method Text1, "Colors", 15,15
        m=1 : s=1
        Function Form1.Unload {
        	read new &ok
        	If mm<>0 then thread mm erase : mm=0:ok=true     
        }
        Layer Form1 {
        	gradient 7,0
        	hold
        	Thread {
        		{
        			Release
        			Pen 0 { Circle Fill 0, m*100, 0.5}
        			m+=s
        			If m>=60 then
        				pen random(1,4)
        				s-!
        			Else.If m<2 then
        				s-!
        				pen random(1,4)
        			End If
        			\\		refresh 5000
        			method Form1, "RefreshAll"
        		}
        	} as mm interval 1000/24
        }
        With Form1, "TitleBarColor",#aaaa88, "TitleTextColor",14, "TitleIconColor",#eeeeee
        Method Form1, "TransparentTitle"
        Method Form1, "Show", 1
        Threads Erase
        Declare Form1 Nothing
        

**Use of external COM objects**

> This example use SAPI (speech API) to display text as the object speaks, using events from the object:

    Module UsingEvents {
          rem Form ! 80,66
          \\ from version 9.9 we have to get the byvalue parameters to variables without & (which used for byref read)
          Declare WithEvents sp "SAPI.SpVoice"
          That$={Rosetta Code is a programming chrestomathy site.
          The idea is to present solutions to the same task in as many different languages as possible, to demonstrate how languages are similar and different, and to aid a person with a grounding in one approach to a problem in learning another. Rosetta Code currently has 913 tasks, 214 draft tasks, and is aware of 707 languages, though we do not (and cannot) have solutions to every task in every language.}
          EndStream=False
          LastPosition=-1
          TxtWidth=0
          Function sp_Word {
                Read New StreamNumber, StreamPosition, CharacterPosition, Length
                Rem:  Print StreamNumber, StreamPosition , CharacterPosition, Length
                If  LastPosition=CharacterPosition Then exit
                LastPosition=CharacterPosition
                Local f$=" "
                If TxtWidth=CharacterPosition+length Then f$=". "
                If length+pos+2>width then Print
                Print Mid$(That$, CharacterPosition+1, Length);f$;
                If f$=". " Then Print
                Refresh
          }
          Function sp_EndStream {
                Refresh
                EndStream=True
          }
          Function sp_Sentence {
                Read New StreamNumber, StreamPosition, CharacterPosition, Length
                if Length>0 and not CharacterPosition=0 then Print
                Print "  ";
                TxtWidth=CharacterPosition+Length-1
          }
          Const  SVEEndInputStream = 4, SVEWordBoundary = 32
          Const  SVESentenceBoundary = 128, SVSFlagsAsync = 1&
     
          With sp, "EventInterests", SVEWordBoundary+SVEEndInputStream+SVESentenceBoundary
          Method sp, "Speak", That$, SVSFlagsAsync
          While Not EndStream {Wait 10}
          Wait 100
    }
    oldVolume=Volume
    Volume 100
    UsingEvents
    Volume oldVolume
    
### About reading the source

> A simple guide to find the start of program:
>
> First in Visual Basic 6 we set fonts for editor a Greek one (so we read English and Greek letters). Then we load M2000.vbp
>
> From  Mod_Text.bas find Sub Main at line 2424 (or near by), and from 2606 look the first call to Form1.something where the system start to query any command in command line.

George Karras

Kallithea Attikis

Greece
