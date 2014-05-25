# Coding Conventions

## Overview

Psybrus is a bit mixed up in places, so probably need to formalise some new conventions, particularly with it using C++11 now, which introduces some new concepts (lambdas, enum class, etc).

## Naming Overview

### Variables
UpperCaseCamelCase:

    int IntName;    
    float FloatName;

### Class Member Variables
UpperCaseCamelCase with underscore suffix:

    int IntMember_;
    float FloatMember_;

### Class Member Functions
lowerCaseCamelCase:

    int intReturningFunction();
    void simpleFunction( int Param );

### Class Name
UpperCase with library/system scope prefix:

    class BcBasicUtilityClass; // (inside Base)
    class ReReflectionClass; // (inside Reflection)
    class ScnSceneObject; // (inside Scene)
    class RsBuffer; // (inside System/Render)
    class GaConfig; // (inside Game)


