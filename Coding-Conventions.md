# Coding Conventions

## Overview

Psybrus is a bit mixed up in places, so probably need to formalise some new conventions, particularly with it using C++11 now, which introduces some new concepts (lambdas, enum class, etc).

Most of these conventions are practiced, however some have been newly introduced and solidified. Any code that does not adhere to the conventions should be corrected as we develop if we know that it isn't going to conflict with anyone else's current work. Before making a change to existing code, run it by another developer first.

## Naming Conventions

### Variables
Locals, static & global.
UpperCaseCamelCase:
```
int IntName;    
float FloatName;
```
### Class Member Variables
UpperCaseCamelCase with underscore suffix:
```
int IntMember_;
float FloatMember_;
```
### Class Member Functions
lowerCaseCamelCase:
```
int intReturningFunction();
void simpleFunction( int Param );
```

### Library/System Prefixing
Should always be 2-3 characters. First capitalised, others not:
```
Bc // Base code
Scn // Scene
Sys // System
Evt // Event
Rs // Render System
Ss // Sound System
```

### Template parameters
UPPER_CASE_UNDERSCORE_SPACED naming:
```
template< typename TYPE >
void func( TYPE Type );

template< typename TYPE, int NOOF_THINGIES >
void func( TYPE Type );

```

### Class Name
UpperCaseCamelCase with library/system scope prefix:
```
class BcBasicUtilityClass; // (inside Base)
class ReReflectionClass; // (inside Reflection)
class ScnSceneObject; // (inside Scene)
class RsBuffer; // (inside System/Render)
class GaConfig; // (inside Game)
```

### Constant Values
UPPER_CASE_UNDERSCORE_SPACED naming:
```
static const int NOOF_WIDGETS = 8;
enum class BcFruit
{
    ORANGE,
    APPLE,
    BANANA
};
```

### Enum Class Name (Preferred over standard enum)
UpperCaseCamelCase with library/system scope prefix:
```
enum class BcFruitType
{
    ORANGE,
    APPLE,
    BANANA
};

enum class RsTextureFormat
{
    RGB,
    DXT1
};
```

### Enum Name (DEPRECATED, Consider using Enum Class)
These should not be used unless there is a good reason to not use an enum class. Enum class makes enums strongly typed, forcing explicit casting, and helps to reduces bugs from treating an enum as an int. Use standard enums with caution.
UpperCaseCamelCase with library/system scope prefix,
and 'e' prefix.
Values prefixed with lower case library/system scope prefix, followed by all caps of uppercased enum name. Otherwise follow constant value rules:
```
enum eBcFruitType
{
    bcFT_ORANGE,
    bcFT_APPLE,
    bcFT_BANANA
};

enum eRsTextureFormat
{
    rsTF_RGB,
    rsTF_DXT1
};
```

## Formatting Conventions

### Indentation
Tabs should *always* be used for indentation up to the current scope, any additional spacing (i.e. for multi line functions) should be using spaces. This means that alignment is always correct no matter what number of spaces there are per tab in other programmers' editors.
```
{
|-->callFunction( 1.0f,
|-->              2.0 );
|-->if( A == B )
|-->{
|-->-->return true;
|-->}
}
```

### Braces
Braces should be on the next line of what they are giving scope, never the same. All for/if/while statements should always use braces:
```
void func()
{
    funcA();
    funcB();
    if( funcC() == 2 )
    {
        funcD();
    }

    while( true )
    {
        ++A;
    }
}
```

### Switch Statements
Case statements within a switch should be on the same line as the braces within the switch scope:
```
switch( Error )
{
case AL_INVALID_NAME:
    BcPrintf( "alBreakOnError: AL_INVALID_NAME\n" );
    break;
case AL_INVALID_ENUM:
    BcPrintf( "alBreakOnError: AL_INVALID_ENUM\n" );
    break;
case AL_INVALID_VALUE:    
    BcPrintf( "alBreakOnError: AL_INVALID_VALUE\n" );
    break;
case AL_ILLEGAL_COMMAND:  
    BcPrintf( "alBreakOnError: AL_ILLEGAL_COMMAND\n" );
    break;
default:
    BcPrintf( "alBreakOnError: Unknown error\n" );
    break;
}
```
### Expression Spacing
Expressions should be spaced out internally with a single space. This improves readability slightly at the cost of screen real estate.=:
```
float Value = ( ( 1.0f + 3.0f ) * 8.0f ) / 2.0f; // <-- GOOD, CORRECT WAY
float Value = ((1.0f+3.0f)*8.0f)/2.0f;           // <-- BAD, INCORRECT WAY
```

## for/if/while Spacing
No space required after the keyword, only inside of the parenthesis:
```
for( auto Value : Array );
while( true );
if( Expression == Value );
```