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