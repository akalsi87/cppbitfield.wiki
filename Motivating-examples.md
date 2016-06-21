# Motivating examples

## Size sensitive structures

    class Foo
    {
        int a : 28;
        int b : 27;
        int c : 2;
        int d : 1;
        int e : 6;

        void * ptr;

        union 
        {
            int * iptr;
            Foo * fptr;
        };
    };

The structure above is laid out in memory very differently depending on the compiler being used. On a x64 machine with MSVC 2013, the size of this structure is 32 bytes but is 24 bytes on GCC 4.8.

The following are the goals of this library:

1. Enable consistent memory across toolchains and platforms and add the ability to statically assert and reason about the data layout.

2. Ensure that we do not add any runtime overhead.

3. Enable better diagnostics in cases where values being assigned into bitfields are too big for the bits assigned to the field.

The structure above could be replaced with:

    class Foo
    {
        DEFINE_BITFIELD_ENUM(
            Fields,
            a,
            b,
            c,
            d);

        DEFINE_BITFIELD_SIZES(
            FieldSizes,
            28,
            27,
             2,
             6);

        DEFINE_BITFIELDS(
            FieldsType,
            Fields,
            FieldSizes);

        FieldsType fields;

        void * ptr;

        union 
        {
            int * iptr;
            Foo * fptr;
        };
    };

The above defines a few types but adds no extra storage. It encapsulates the use of the bitfields and ensures they have the same size everywhere.

Access is through `get` and `set` methods. Let's add methods to `Foo` to get and set the `a` field.

    int Foo::GetA() const
    {
        return fields.get<Fields::A, int>();
    }

    void Foo::SetA(int x)
    {
        fields.set<Fields::A>(x);
    }

The offsets and masks for all fields are computed at compile time so the performance should be identical to the structure laid out in the first case, except when asserts are enabled because of runtime checks to avoid assigning larger values to fields than they could hold. The library will assert (in an asserted build) if `a` is assigned a 29 bit value.

