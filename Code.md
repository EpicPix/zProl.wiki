**Grammar is in [Zld](ZldFormat) format**

## Function Declaration

Grammar

```zld
def Parameter:
  $Type $Identifier

def ParameterList:
  $Parameter {, $Parameter}

def inline keyword FunctionModifier:
  native
  inline

def FunctionModifiers:
  { $FunctionModifier $Whitespace }

def inline chars LineCodeChars [$Whitespace] <=> <\>>

def Code:
  \{ {$Statement} \}
  $LineCodeChars $Statement

tok Function:
  $FunctionModifiers $Type $Identifier ( [$ParameterList] ) $Code
  $FunctionModifiers $Type $Identifier ( [$ParameterList] ) ;
```

Example
```zprol
native void test(int test);
inline void test(int test, int abc) {}
void test(int test) {}
```

## Return Statement

Grammar
```zld
def ReturnStatement:
  return $Expression ;
  return ;
```

Example
```zprol
return;
return 1 * 1;
```

## Function Call Statement

Grammar
```zld
def Argument:
  $Expression

def ArgumentList:
  $Argument {, $Argument}

def FunctionCallStatement:
  $Identifier ( [$ArgumentList] ) ;
```

Example
```zprol
test();
test(1, 2, 3);
```

## Assignment Statement

Grammar
```zld
def Accessor $Identifier { . $Identifier }

def AssignmentStatement:
  $Accessor = $Expression ;
```

Example
```zprol
test = 1;
test.example = 2 + 2;
```

## Create Assignment Statement

Grammar
```zld
def CreateAssignmentStatement:
  $Type $Identifier = $Expression ;
```

Example
```zprol
long abc = 123;
int def = 2;
```