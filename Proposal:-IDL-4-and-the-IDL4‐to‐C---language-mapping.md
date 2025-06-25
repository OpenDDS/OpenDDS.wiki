In general, the IDL4 mapping is similar to the previous mappings (C++11 and IDL to C++ 1.3), with significant differences shown in tables below.  Code generation on the backend, however, will be somewhat different and even more so for the Java mapping.  Aside from replacing the TAO IDL backend with one that does not reference TAO, the OpenDDS IDL compiler has the basic infrastructure required to achieve the mapping.

The backend of the OpenDDS IDL compiler will need to generate client side C++ files to contain the additional code for the following IDL constructs.
* module - already implemented
* exception - not needed
* interface (only local interfaces)
* typedef - already implemented, but may need to support typedefs of new types
* struct - already implemented, but changed in IDL4-to-C++ (see below)
  * struct inheritance (not yet implemented -- needs frontend support)
* const - already implemented, minor change in IDL4-to-C++ (see below)
* union - already implemented
* enum - already implemented
* sequence - already implemented, but need to support sequences of newly-supported types (interface)
  * sequences of interfaces are used in the core spec (DataReaderSeq and ConditionSeq) and XTypes dynamic lang binding
* array - already implemented
* valuetype (simple usage, no inheritance/abstract/valuebox/factory/truncatable/etc)

The term “Building Block” is used within the spec to describe the specific category of the translation from IDL to the target language.  According to section A.2 Annex B of the IDL4 to C++ Language Mapping, the DDS specific mappings include the following Building Blocks.

* Need to have
  * Core DataTypes
    * modules, constants, integer types, floating point, char, wchar, string, wstring, boolean, octet, sequence, array, struct, and union.
  * Interfaces – Basic
  * Value Types (partial)
  * Extended Data Types
    * Features of this building block:
      * Structures with Single Inheritance
      * Extended Union Discriminators (wchar, octet)
      * Maps
      * Bitsets
      * Bitmasks
      * 8-bit Integer Types (already supported)
      * Explicitly-Named Integer Types (already supported)
    * These should all eventually be supported, but for the most part they’re not required to compile the spec’s IDL except…
      * octet-discriminated unions in core XTypes
      * struct inheritance could simplify the security spec IDL
  * Anonymous Types (some support already exists)
  * Annotations
* Probably don't need
  * Interfaces – Full
  * Any
  * CORBA-Specific – Interfaces
  * CORBA-Specific – Value Types
  * Components – Basic
  * Components – Homes
  * CCM-Specific
  * Components – Ports and Connectors
  * Template Modules

The IDL4 to C++ Language Mapping is similar to the C++11 Language Mapping.  There are a few differences noted below.

| Language Construct | IDL-to-C++11 | IDL4-to-C++ |
|--------------------|--------------|-------------|
| C++ keywords | Prefixed with _cxx_ | It is stated in 7.1.2 that they are prefixed with _, but in A.1.10.1 it says _cxx_ is the prefix. Additional keywords: atomic_cancel, atomic_commit, atomic_noexcept, char8_t, co_await, co_return, co_yield, concept, consteval, constinit, nullptr, reflexpr, requires, static_assert, synchronized. [xorg is listed as a keyword, but I believe this is a typo] |
| Explicitly-Named Integer Types | None | int8, uint8, int16, uint16, int32, uint32, int64, uint64 |
| Interface | Operations map to virtual functions. | Operations map to pure virtual functions. |
| const | Maps to constexpr for numeric constants and const for strings. | Maps to constexpr for all const types. Uses string_view for strings. |
| traits | Defined as IDL::traits<T>. | templates defined in the omg::types namespace, also referenced as CORBA::traits<T>, and, with regards to map traits, they are referred to as IDL::traits<T> |
| “bound” traits | defined to be std::integral_constants with a type of uint32_t | defined to be std::integral_constants with a type of size_t |
| struct | Mapped to C++ classes with accessors for fields. | Mapped to structs with direct access to members.  Includes swap, operators !=/==. |
| union | | wchar and octet are valid discriminator types. |
| map | “bound” trait only for bounded maps. | “bound” trait for both bounded and unbounded maps. |
| Additional Annotations | | @value, @default, @default_literal, @range, @min, @max, @external, @verbatim, @service, @oneway, @ami, @cpp_mapping |
| string or wstring| Bounded string must be distinct from unbounded string. | Must define omg::types::string and omg::types::bounded_string<N>, but can both be aliases of std::string |

| Language Construct | IDL-to-C++ "classic" | IDL4-to-C++ |
|--------------------|----------------------|-------------|
| valuetype          | Includes OBV_* derived class; Derives from ValueBase | No OBV_* derived class; no ValueBase |


The IDL4 to Java Language Mapping is significantly different from the IDL to Java Language Mapping 1.3.  In addition to changing the way constructs are mapped, it provides two naming schemes which change the style of the generated code, additional reserved names (assert, enum, and strictfp), and support for long double (as java.math.BigDecimal).

| Language Construct | Java Mapping 1.3 | IDL4-to-Java |
|--------------------|------------------|--------------|
| Interface | Public Signature and Operations Interfaces | Single public interface |
| Constants | Public Interface | Public Final Class |
| Sequence | Java Array | Basic Types: specific type that extends List<E>, Non-Basic Types: List<E> |
| Structure | Implements org.omg.CORBA.portable.Streamable, Has field instances. | implements java.io.Serializable, Has accessors for fields. |
| Union | Discriminator method named discriminator | Discriminator method named get_discriminator or getDiscriminator (depends on naming scheme) |
| Enum | Public class, Static method from_int to create enum from integer. | Public enum, Static method valueOf to create enum from integer. |
| Typedef | Direct type replacement in generated code. Holder classes are generated for sequences and arrays. | Direct type replacement in generated code. |
| Value Types | All value types implement ValueBase | Abstract helper class with the suffix Abstract.  Concrete class extends helper class. |
| Any | Contains stream related methods, insertion/extraction for TypeCode, strings, java.io.Serializable | |
| Additional Annotations | | @value, @default, @default_literal, @range, @min, @max, @external, @verbatim, @service, @oneway, @ami, @cpp_mapping |

“Implementers of this specification that target a technology different than CORBA may map Int8 and UInt8 to typedefs in a different module. For example, a typedef for int8 for DDS could be mapped to DDS::Int8.”

# Core C++ Plan

1. Create a new language mapping for IDL4 to C++11 based on the existing C++11 mapping.
   1. Use new language mapping in one test. This test should be extended as additional capabilities are implemented.
2. Update support for structs (direct access to members).
3. Update support for const
4. Update support for string and wstring
5. Implement support for local interfaces.
6. Implement support for local interface types when used in
   1. sequences
   2. unions
   3. arrays
   4. structs
   5. others?
7. Implement partial support for valuetype
8. Implement support for built-in annotations required by the IDL that comes from the specs
   1. @external
   2. @optional
9. Complete the support for anonymous types
10. Implement some support for Extended Data Types required by the IDL that comes from the specs
11. Demonstrate the language mapping can handle
    1. Core DDS IDL
    2. XTypes/DynamicData IDL
    3. RTPS (w/ DDS Security)
12. Convert OpenDDS core library to language mapping
13. Convert tests to language mapping
14. Remove obsolete C++ language mappings

# Plan for Java

1. Incorporate idl2jni into opendds_idl.
2. Update support for interface
   1. Add a test and keep extending the tests as capabilities are added.
3. Update support for constants
4. Update support for sequences
5. Update support for structs
6. Update support for union
7. Update support for enum
8. Update support for typedef
9. Implement support for valuetypes
10. Gap analysis to determine if there are any remaining gaps between C++ and Java support
11. Remove idl2jni

# Additional C++/Java Plan

These may require changes in the IDL frontend.

In general, each of these features should be a vertical slice, i.e., it should be supported in
* The IDL frontend
* The IDL backends
  * C++
  * Java
* DCPS Layer
* Transport Layer (RTPS et al)
* Tests

1. Support escaping C++ keywords
2. Implement support for traits and bound traits
3. Support the following annotations (some are already supported, some don’t have any impact on the language mapping)
   1. @optional (xtypes, struct)
   2. @must_understand (xtypes, struct)
   3. @non_serialized (xtypes, struct)
   4. @id(xtypes, struct and union except discriminator)
   5. @hashid(xtypes, struct and union except discriminator)
   6. @external (xtypes, struct and union except discriminator)
   7. @try_construct (xtypes, struct and union except discriminator)
   8. @key (xtypes, struct and union discriminator)
   9. @bit_bound (xtypes, enum and bitmask)
   10. @extensibility (xtypes, type declarations)
   11. @mutable (xtypes, type declarations)
   12. @appendable(xtypes, type declarations)
   13. @final(xtypes, type declarations)
   14. @nested(xtypes, type declarations)
   15. @default_nested (xtypes, type declarations)
   16. @default_literal(xtypes, enum)
   17. @value(xtypes, enum)
   18. @position(xtypes, bitmask)
   19. @autoid (xtypes, module, struct, and union)
   20. @verbatim(xtypes)
   21. @default (not in xtypes spec)
   22. @range (xtypes)
   23. @min (xtypes)
   24. @max (xtypes)
   25. @service (not in xtypes spec, declares service, e.g., DDS)
   26. @cpp_mapping (not in xtypes spec, customized mapping)
4. Support extended data types
   1. Structures with Single Inheritance
   2. Union Discriminators (wchar, octet)
   3. Maps
   4. Bitsets
   5. Bitmask