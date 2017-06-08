# Compiler Options

## j2s.compiler.interface.casting

Values: enable/__disable__

If interface casting is disabled(by default), #castObjectAs won't be generated for #methodA(instanceA) invocation for #methodA(InterfaceA) and #methodA(InterfaceB) definitions, as in most cases instanceA won't be instance of InterfaceB and #castObjectAs is unnecessary

## j2s.compiler.method.overloading

Values: __enable__/disable

If method overloading is enabled(by default), #castObjectAs will be generated, else it won't be generated.


