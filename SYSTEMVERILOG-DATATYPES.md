# **SYSTEMVERILOG DATATYPES**
## Sections
- [TYPEDEF](#typedef)
    * [Syntax](#syntax)
    * [Benefits](#benefits)
    * [ClassSyntax](#classsyntax)
- [STRUCT](#struct)
    * [StructSyntax](#structsyntax)
    * [Packed](#packed)
    * [Unpacked](#Unpacked)
- [UNION](#union)
    * [UnionSyntax](#unionsyntax)
- [ENUM](#enum)
    * [EnumSyntax](#enumsyntax)
    * [EnumMethods](#enummethods)
## **TYPEDEF**
In SystemVerilog, typedef is used to give a new name to an existing data type. This can be useful when you have a complex data type that is used in multiple places in your code.
---
### Syntax:

            typedef data_type new_name[Range];
---

> NOTE: Few data types have inherent typedef means even though we don't declare them as typedef they will act as user defined datatype. 

    Example : class eth_pkt;
                ...
              endclass
     here class is not a data type but its a keyword.

     module top;
        eth_pkt pkt;
        ---
    endmodule

    here eth_pkt behaves as user defined datatype. 
    pkt is a variable. 




### **Benefits:**
- <span style="color:orange">Improved readability:</span> By giving a complex data type a descriptive name, the code becomes easier to read and understand. 
        
        Example: instead of using bit [7:0] to declare an 8-bit vector
                 you can use typedef bit [7:0] ubyte;

                now we can use ubyte whereever we wants to declare 8bit bit datatype

                class sample;           |       typedef bit [7:0] ubyte;
                    rand bit [7:0]A;    |       class sample;
                                        |           rand ubyte A;            
                endclass                |       endclass

- <span style="color:orange">Increased maintainability:</span> If you need to change the definition of a complex data type, you only need to modify the typedef statement. Without typedef, you would need to find and modify every instance of the data type in your code.
    
        Example: typedef eth_pkt pktQ[$];
        now pktQ will be act as datatype.
- <span style="color:orange">Reduced errors:</span> By using typedef to define complex data types, you can reduce the risk of errors caused by using the wrong data type.
- <span style="color:orange">Improved code reuse:</span> By defining complex data types with typedef, you can reuse them in multiple modules and packages.
---
### <span style="color:green">Example 1:</span>

    Declare array(size = 10) of dynamic array(size = 5) of queue of integers(3)
    note : while normal declaring of variable: ->
            if your using typedef: <-

            according to question this multidimension can hold the integer value means datatype is int

            integer A[9:0][5][$:3];

            using typedef 

            typedef integer Q[$:3];         |           typedef integer Q[9:0][5][$:3];
            typedef Q QDA[5];               |    
            typedef QDA QDA_A[9:0];         |           module top;
                                            |                Q  var;
            module top;                     |                ---
                QDA_A var;                  |                endmodule
                ---
            endmodule

---   

### <span style="color:green">Example 2:</span>         

- A `typedef` is used to provide a forward declaration of the class.
- In some cases, the class needs to be instantiated before the class declaration. In these kinds of situations, the typedef is used to provide a forward declaration of the class.

### ClassSyntax:
    typedef class class_name;       

* consider two classes c1 and c2.
* c2 is instantiated inside c1 and c1 inside c2. 
* Both classes need the handle of each other.
* As execution will happen in sequential order. Dependency between both the classes leads to a compilation error.

`without typedef/forward declaration of class`

    //class-1
        class c1;
            c2 c;    //using class c2 handle before declaring it.
        endclass

    //class-2
        class c2;
            c1 c;
        endclass
 
    module typedef_class;
        initial begin
            c1 class1;
            c2 class2;
            $display("Inside typedef_class");
    end
    endmodule

    OUTPUT :
                ERROR VCP2000 "Syntax error. Unexpected token: c2[_IDENTIFIER]." "testbench.sv" 2  5
                FAILURE "Compile failure 1 Errors 0 Warnings  Analysis time: 0[s]."

>The compilation error of the above example can be avoided by using a typedef.

`with typedef/forward declaration of class`

    typedef class c2;
    //class-1
        class c1;
            c2 c;    //using class c2 handle before declaring it.
        endclass

    //class-2
        class c2;
            c1 c;
        endclass
 
    module typedef_class;
        initial begin
            c1 class1;
            c2 class2;
            $display("Inside typedef_class");
    end
    endmodule

    OUTPUT :
                Inside typedef_class
---            

## **STRUCT**
A struct is a collection of variables of different types into a single entity. 
There are some requirement where you might need to keep track different datatypes for large quantity.
In SPI controller we have used address register, data register and control register being declared as one register what if theres a requirement where we have few more extra registers and need to declare all of them seperatly.
At this kind of situtation we can use structure.
---
### StructSyntax:
> WITHOUT TYPEDEF

            struct {
                DATA_TYPE1 VAR1;
                DATA_TYPE2 VAR2;
                ...
            }

> WITH TYPEDEF

                UPACKED                 |               PACKED
     ___________________________________|___________________________________      
                                        |     
        typedef struct {                |        typedef struct packed{   
                DATA_TYPE1 VAR1;        |               DATA_TYPE1 VAR1;
                DATA_TYPE2 VAR2;        |               DATA_TYPE2 VAR2;
                ...                     |               ...
        }                               |           }
---

### Packed:
* Packed structures are stored in memory as a contiguous block of bytes, with each member of the structure occupying a fixed number of bits.(The elements are packed tightly in memory without any gaps. This means that the memory layout of a packed structure is similar to a single vector.)
* Packed structures are useful for modeling hardware structures, such as registers or buses, where the data is packed into a fixed-size block.
    
    Example:
        typedef struct packed {
            bit [7:0] byte1;
            bit [7:0] byte2;
            bit [7:0] byte3;
        } packed_struct_t;
        
![Screenshot 2024-05-09 092038](https://github.com/NISHUNISARGA/SystemVerilog_Datatypes/assets/38137323/aeb5972b-d7ab-44f7-b151-2c012b68a139)
---
### Unpacked:
Unpacked structures are stored in memory as separate variables, with each member of the structure occupying its own memory location. Unpacked structures are useful for modeling software data structures, such as records or objects, where the data is spread out in memory.
    
    Example:
        typedef struct packed {
            bit [7:0] byte1;
            bit [7:0] byte2;
            bit [7:0] byte3;
        } packed_struct_t;

![Screenshot 2024-05-09 095217](https://github.com/NISHUNISARGA/SystemVerilog_Datatypes/assets/38137323/3f35f1e3-05db-47bd-b70e-99f5cefc1982)

> [click here to know more](<http://www.testbench.in/SV_07_STRUCTURES_AND_UNIOUNS.html>)
---
### **[Example](<https://github.com/NISHUNISARGA/SystemVerilog_Datatypes/blob/main/EX_struct>)**

> <span style="color:yellow">Note:</span> class also groups the different datatypes variable into multiple entity but class is a dynamic datatype where as structure is static datatype and in structure we can't write constraints, methods(tasks and fucntions).
 
 * To access the elements of the structure we have to use the '.'(XMR)

        example: 
             grocery_list.name = "APPLE";
             grocery_list.price = 30;
             grocery_list.quantity = 10;

## **UNION**
- Unions are similar to structures that can contain different data types members except they share the same memory location. Hence, it is memory efficient data structure. But it also restricts the user to use one member at a time.
---
![Screenshot 2024-05-13 113454](https://github.com/NISHUNISARGA/SystemVerilog_Datatypes/assets/38137323/fc1b6e9f-be9f-43dd-8674-2545dacc72b7) ![Screenshot 2024-05-13 113508](https://github.com/NISHUNISARGA/SystemVerilog_Datatypes/assets/38137323/6dd02c41-2839-4b16-8d50-75ef71384486)
---
### UnionSyntax:
    union <union_name> {
            <data_type> <member_name_1>;
            <data_type> <member_name_2>;
            <data_type> <member_name_3>;
            ...
            <data_type> <member_name_n>;
        }<union_name>;

### **[Example](<https://github.com/NISHUNISARGA/SystemVerilog_Datatypes/blob/main/EX_union>)**
---
## **ENUM**
An enumerated data type is a user-defined data type that consists of a set of named values, called enumerators. Enumerated data types are useful for defining a set of related values that have a specific meaning in a particular context.
---
### ENUMSyntax:
    enum {
        identifier_1=value,
        identifier_2=value,
        ...
    }enum_name

### **Example:**
    enum {
        slave_1 = 0001,
        slave_2 = 0010,
        slave_3 = 0100,
        slave_4 = 1000,
    }slave_sel;


    enum { 
        red,
        green,
        blue,
        yellow,
        white,
        black 
    } Colors;

- The default value will be 0 for 1st name and for rest it will be incremented by 1.
- In the above example by default variable will get the default value of 0,1,2,3,4,5 respectively from red.
- The values can be set for the each names 
- The values can be set for some of the names and not set for other names.
- A name without a value is automatically assigned an increment of the value of the previous name.

        enum { 
            red = 3,
            green,
            blue,
            yellow = 11,
            white,
            black = 20 
        } Colors;

- In the above example `red` is being assigned with 3, `yellow` with 11 and `black` with 20.
- The `green` will take increment value of `red` i.e, 4 and `blue` will take increment value of `green` i.e, 5.
-  The `white` will take increment value of `yellow` i.e, 12.

### **Defining new data types as enumerated types**

    typedef enum {
        slave_1 = 0001,
        slave_2 = 0010,
        slave_3 = 0100,
        slave_4 = 1000,
    }slave_sel;

### **EnumMethods:**

        Method   	 |                 Description
    -----------------|--------------------------------------------------------------------------
        first()	     |   returns the value of the first member of the enumeration
        last()	     |   returns the value of the last member of the enumeration
        next()	     |   returns the value of the next member of the enumeration
        next(N)	     |   returns the value of the next Nth member of the enumeration
        prev()	     |   returns the value of the previous member of the enumeration
        prev(N)	     |   returns the value of the previous Nth member of the enumeration
        num()	     |    returns the number of elements in the given enumeration
        name()	     |   returns the string representation of the given enumeration value

### **[Example1](<https://github.com/NISHUNISARGA/SystemVerilog_Datatypes/blob/main/EX_enum_1>)**
### **[Example2](<https://github.com/NISHUNISARGA/SystemVerilog_Datatypes/blob/main/EX_enum_2>)**
