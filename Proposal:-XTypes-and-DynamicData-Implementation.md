# Overview

The following list contains tasks organized by dependency and priority:

1. Retire `tao_idl`
   1. Support additional types and annotations
2. Make `DynamicDataXcdrReadImpl` support different types (reader vs. writer)
   1. Finish `DynamicType` and `DynamicData` so we can run an end-to-end test in homogenous and mixed environments
      1. Replace `MetaStruct` with `DynamicData`
      2. Make `DynamicData/DynamicType` available in Java
3. Use `DynamicData` for `Observer`
   1. Make `Observer` available in Java (depends on 2.a.i)
4. Optimize the `TypeObject` implementation (if possible)
   1. Only generate complete type objects
5. `ValueReader/ValueWriter` improvements
   1. Templatize `vread/vwrite`
      1. Support `TryConstruct` in `vread`
         1. Unify marshalling and `vread/vwrite`
            1. Implement the DDS-XML and DDS-JSON specs.
            2. XCDR1 for appendable and mutable types.
6. Retire `idl2jni`
7. Improve the performance of `DynamicDataXcdrReadImpl`
8. Address language binding issues and improvements

## References

* https://github.com/OpenDDS/OpenDDS/wiki
* https://github.com/OpenDDS/OpenDDS/wiki/DynamicData-Semantics
* https://github.com/OpenDDS/OpenDDS/wiki/Proposal:-@optional-support
* https://github.com/OpenDDS/OpenDDS/wiki/Proposal:-Changes-to-ValueReader-Interface-to-support-additional-serialization-formats
* https://github.com/OpenDDS/OpenDDS/wiki/Proposal:-IDL-4
* https://github.com/OpenDDS/OpenDDS/wiki/Proposal:-XTypes-and-DynamicData-Implementation
* https://github.com/OpenDDS/OpenDDS/wiki/Status-of-ValueReader-and-ValueWriter-implementations
* https://opendds.readthedocs.io/en/latest-release/devguide/xtypes.html#unimplemented-features
* https://opendds.readthedocs.io/en/latest-release/devguide/introduction.html#introduction-idl-compliance

# Implement Simple MemberDescriptor for ValueWriter/ValueReader

Currently, ValueWriter/ValueReader take a DDS::MemberDescriptor which is overkill.
Implement a simpler version that only has the required information.

# Make `DynamicDataXcdrReadImpl` take buffers from assignable types

## Problem

Instances of `DynamicDataXcdrReadImpl` are constructed with a DynamicType which is the type of the local reader.
They are also constructed with a buffer containing the marshaled sample from the writer.
The writer may be using a different but assignable type.
If the type used by the writer is not exactly the same as the reader, the `DynamicDataXcdrReadImpl` instance can return an error.

## Objective

Make `DynamicDataXcdrReadImpl` behave correctly when the data is from an assignable but not type identical writer.

## Approach

Initialize `DynamicDataXcdrReadImpl` with the DynamicType of the local writer.
Assume that the serialized data is from an assignable type.

## Testing

There should be three tests for DynamicDataXcdrReadImpl:
1. Construct with a buffer from an identical type.  All data in the sample should read without errors.
2. Construct with a buffer from an assignable but not identical type.  All data in the sample should read without errors.
3. Construct with a buffer from a non-assignable type.  Some of the data should have read errors.

# Random access optimization of `DynamicDataXcdrReadImpl`
Once a member is read, the offset of that member in the binary stream can be cached.
If `DynamicDataXcdrReadImpl` is used directly, i.e. not as a backing store for `DynamicDataImpl`, this will always be a benefit since subsequent reads for the same member have the position of the member in the stream already.
If it is used as a backing store for `DynamicDataImpl`, the benefit may be less since the value of the same member is also cached in `DynamicDataImpl`. But it may be useful when reading a succeeding member in the member order defined by the type -- it can jump to the greatest cached offset that still precedes the targeted member and start from there instead of from the beginning of the stream. However, this will be limited to final and appendable types since the order of the members is the same between the type definition and the binary data.

# Implement a common test harness for all DynamicData implementations

Implement a common test harness that can be used against all DynamicData implementations to ensure that they are complete and operate the same with respect to each other.

# Only Generate CompleteTypeObjects

Cyclone DDS requires CompleteTypeObjects.
Change `opendds_idl` to only produce CompleteTypeObjects.
MinimalTypeObjects are still useful so a function for converting from complete to minimal is necessary.
See https://github.com/OpenDDS/OpenDDS/discussions/4271 for an analysis of how the code size will be impacted.

# Finish `DynamicDataFactory`

Complete the implementation of `DynamicDataFactory`.

# End-To-End Dynamic Types and Data

The goal of this project is to advance the XTypes and DynamicData implementation to the point that a user can create a dynamic type, create dynamic writers and readers from that type, write dynamic data samples, and read dynamic data samples.

## Finish Existing Classes

The implementations of `MemberDescriptor`, `DynamicTypeMember`, `TypeDescriptor`, and possibly `DynamicType` are incomplete.
Completing these implementations will provide the foundation for subsequent development.

## Implement `DynamicTypeBuilderFactory` and `DynamicTypeBuilder`

Implement `DynamicTypeBuilderFactory` and `DynamicTypeBuilder`.
Not all methods of `DynamicTypeBuilderFactory` need to be implemented.
Do not worry about recursive types.

Recursive types present a problem.
`DynamicTypeBuilder` only accepts `DynamicTypes`.
Thus, it is impossible for a type to be recursive given the interfaces in the spec.
One plan for handling this is to make `DynamicTypeBuilder` inherit from `DynamicType`.
For implementation, there would be a copyable "core" shared by both.
When the builder `build`s, the core would be copied to the new `DynamicType`.
The `delete_type` method should clear the core to break cycles.
Support for recursive types will be added later.

## Implement a method to convert `DynamicType` to `TypeObject`

Given a `DynamicType`, the user can create a dynamic writer or reader.
When doing so, the `DynamicType` must be converted to a `TypeObject` for discovery.
Specifically, the `DynamicType` must be converted to a `CompleteTypeObject` and from there could be converted to a `MinimalTypeObject`.

## Add a test for this scenario

# End-To-End Recursive Dynamic Types and Data

The goal of this project is to advance the XTypes and DynamicData implementation to the point that a user can create a recursive dynamic type, create dynamic writers and readers from that type, write dynamic data samples, and read dynamic data samples.

## Extend `DynamicTypeBuilderFactory` and `DynamicTypeBuilder` for recursive types

Update these classes for recursive types.
The `delete_type` method should clear the core to break cycles.

## Extend support for converting `DynamicType` to `TypeObject` for recursive types

## Add a test for this scenario

# Round-trip tests

Implement a series of tests involving a mix of static and dynamic writers and readers.
Each test has two writers and two readers all using the same or compatible types.
Writer A writes a sample which is read by Reader B.
Writer C writes the sample which is read by Reader D.

The different test scenarios should explore two dimensions.
First, the choice of static vs. dynamic for each writer and reader.
This ensures that static and dynamic entities can interact.
The second dimension is whether or not the sample is mutated between B and C.
This dimension helps prove that the C++ and DynamicData implementations are comparable.

# Implement XCDR1 for appendable and mutable

This would apply to C++ objects and DynamicData.

# Resolve major problems with DynamicDataAdapter

# Support missing types and annotations

* bitmask
* bitset
* map
* Other built-in annotations?

This is largely focused on the IDL compiler.

We should also support arbitrary annotations in `TypeObject` at some point.
If we can get these annotations we could provide them to the user in `ValueReader` and `ValueWriter` and in other cases.

# Replace `MetaStruct` with `DynamicData`

Assumes that CompleteTypeObjects are available.

## Rewrite content filtering to use DynamicData

## Rewrite multi-topic to use DynamicData

## Remove `MetaStruct`

# Define the Observer interface in terms of IDL and use DynamicData

With DynamicData, the Observer interface can be defined in IDL.

## C++
## Java

# Proposal for ValueReader, ValueWriter, and ValueWrapper (including Common TryConstruct Code)

This proposal contains a number of long term goals like consolidating ValueReader/ValueWriter and Serializer, providing a common interface for dynamic/reflective access and the possibility of completely generic serialization code while enabling a number of use cases that are currently not supported (it does not address XCDR1 support and DynamicTypeFactory). 

## What is TryConstruct?  What do we have to do to correctly implement TryConstruct?

TryConstruct makes type assignability more flexible by allowing greater variance between types.  TryConstruct is covered in 7.2.2.7.  TryConstruct applies the activity of trying to construct an object of one type (T1) from an object of another type (T2).  TypeAssignability takes into account TryConstruct behavior to determine if T2 is assignable to T1.  Practically, TryConstruct applies when constructing a C++ object from a buffer (deserialization) or validating a buffer that could later be used for DynamicData.  Specifically, the DISCARD behavior may cause the entire sample to be discarded.

TryConstruct specifies three annotations:  TRIM, USE_DEFAULT, and DISCARD (default).  These are annotations supplied by the reader, i.e., the type of the writer is not considered.  The annotations can be applied to struct members, union discriminators, union members, array elements, sequence elements, map keys, and map values.

The logical model for TryConstruct is to attempt to construct a member or field from a received value.  If the construction works, proceed.  If the construction fails, then the action is determined by TryConstruct behavior.

DISCARD (default) causes a construction failure to propagate to the aggregate or collection.

USE_DEFAULT causes a construction to always succeed by supplying a default value.

TRIM is for strings, sequences, etc. and says that value beyond what the receiver can represent can be discarded.  JRW:  It is unclear if the additional elements are checked for TryConstruct or must understand.

Every received sample must be checked for DISCARD in the event that it causes the sample to be dropped.  USE_DEFAULT and TRIM can be applied at the point that a value is extracted from a buffer.

| Type            | DISCARD Check |
|-----------------|---------------|
| struct          | If any DISCARD member cannot be constructed, then fail. |
| union           | If the discriminator cannot be constructed and is marked DISCARD, then fail.  If the selected member is DISCARD and cannot be constructed, then fail. |
| array           | If element is DISCARD and any element cannot be constructed or the received array is too long, then fail. |
| sequence        | If element is DISCARD and any element cannot be constructed.  If the received sequence is too long, then fail. |
| map             | If key is DISCARD and any key cannot be constructed, then fail.  If element is DISCARD and any element cannot be constructed, then fail.  If the received map is too long, then fail. |
| string          | If received string is too long, then fail. |
| Everything else | Construction cannot fail.  This simplifies the checks of aggregates and collections. |

Adopting a tree-like view of a data structure, then every link has a TryContruct behavior.  If there is some path from the root to a leaf where every link is DISCARD, then the entire buffer must be checked for DISCARD upon receipt.  Otherwise, the received buffer will always deserialize correctly using a combination of USE_DEFAULT and TRIM.  

## Implement DynamicTypeBuilderFactory, DynamicTypeBuilder, and DynamicDataFactory.

* DynamicTypeBuilderFactory should be straightforward to implement.
  * It should create and cache primitive types for reuse.
  * A number of other methods may not be implemented.
  * The delete_type method must be implemented to handle recursive types.  It should reset all references to DynamicTypes in the target object to break cycles.  
* DynamicTypeBuilder should be straightforward to implement.
  * DynamicTypeBuilderImpl will retain a reference to the DynamicTypeImpl that allows it to add members and perform the necessary mutations.
  * Most of the other methods dispatch to the DynamicTypeImpl.
  * The build method returns the DynamicTypeImpl while converting it to DynamicType.
* One DynamicTypeBuilderFactory and DynamicTypeBuilder are implement, all code that creates DynamicTypes should be converted to use them.
* DynamicDataFactory is partially implemented and called DynamicDataFactoryInter.
  * Complete the IDL for this interface.
  * Rename the existing support to DynamicDataFactoryImpl.

## Always generate CompleteTypeObject in opendds_idl

* This is necessary for the next step.
* MinimalTypeObjects will be generated as needed.
* DynamicTypes will be generated as needed.
* Remove support for generated MinimalTypeObjects in opendds_idl.

## Improve TypeLookupService.

* The TypeLookupService is not a service.  It is a cache of types for local and remote endpoints.  The first order of business is to rename it to reflect its actual function.  JRW proposes TypeCache.
* TypeBundle is an RcObject consisting of (minimally) a MinimalTypeIdentifier, MinimalTypeObject, CompleteTypeIdentifier, CompleteTypeObject, DynamicType, and a reference count.
  * TypeCache has the follow insert use cases:
    * Insert a MinimalTypeObject.  This is for remote endpoints that only support MinimalTypeObjects.  The corresponding MinimalTypeIdentifier can be used as a hint or derived.  The CompleteTypeIdentifier, CompleteTypeObject, and DynamicType are not set.
    * Insert a CompleteTypeObject.  This is for local endpoints and remote endpoints that support CompleteTypeObjects.  The corresponding CompleteTypeIdentifier, MinimalTypeIdentifier, and MinimalTypeObject can be derived.  The DynamicType when created is the responsibility of the TypeCache; it must use the factory to create and destroy it.
    * Insert a DynamicType.  This is for local DynamicDataWriters and DynamicDataReaders.  The CompleteTypeIdentifier, CompleteTypeObject, MinimalTypeIdentifier, and MinimalTypeObject are derived.  The TypeCache is not responsible for the DynamicType; since the user create it, the user must delete it.
  * Constructing a TypeBundle from a CompleteTypeObject or DynamicType results in all members being populated.  Constructing a TypeBundle from a MinimalTypeObject results in only the MinimalTypeIdentifier and MinimalTypeObject being populated.  Code that uses TypeBundles must be prepared for the possibility that the complete and DynamicType members are not initialized.
* The TypeCache will consist of at least three maps:
  * MinimalTypeIdentifier -> TypeBundle
  * CompleteTypeIdentifier -> TypeBundle (may be combined with the first)
  * GUID -> Set of TypeBundles representing the endpoint type and all dependencies
* The TypeCache will have atomic insert with the invariant that all dependencies are in the TypeCache.  Types are inserted with respect to a GUID that is either a local or remote reader.  The types being inserted and the TypeCache are evaluated to see if all dependencies are resolved.  If so, the types are added to the set of TypeBundles for that GUID and their reference count is increased.  Then, the types are inserted (if the reference count is now 1) into the indexes that allow looking up by TypeIdentifier.
* The TypeCache will have atomic erase.  Types are erased with respect to a GUID, i.e., the local or remote endpoint is gone.  All of the types in the TypeBundle set for that GUID have their reference count decremented.  If the reference count reaches zero, the TypeBundle is removed from the indexes that allow looking up by TypeIdentifier.
  * This schema allows type information to be purged when it is no longer needed.
* The existing TypeLookupService indicates what retrieval functions might be necessary.  It may be good to consider atomicity in the design of these functions.  That is, for assignability, it may be desirable to get all types that may be necessary in a single call instead of considering them one by one.
* This design will require changes in code generation and writer/reader creation.  At the point that a reader or writer is added to discovery, i.e., it has a GUID, the type and all dependencies should be added to the TypeCache.
* This design will require changes to SEDP.  When discovering a remote entity, SEDP must check if all dependencies are present before added to the TypeCache.  Otherwise, it must use the TypeLookup endpoints to acquire the necessary TypeObjects and then insert into the TypeCache.
* Remove from DynamicTypeImpl
  * TypeIdentifier minimal_ti_;
  * TypeMap minimal_tm_;
  * TypeIdentifier complete_ti_;
  * TypeMap complete_tm_;
  * bool preset_type_info_set_;
  * TypeInformation preset_type_info_;

## Make ValueReader XTypes aware

It should support all mutability modes (final, appendable, mutable), TryConstruct, etc.  The necessary details would be conveyed through the ValueReader interface.

	// Here is a typical usage of ValueReader for deserializing a struct with error handling omitted.
	vr.begin_struct();
	XTypes::MemberId member_id;
	const MemberHelper helper;
	while (vr.begin_struct_member(member_id, helper)) {
		switch (member_id) {
			// Read and assign.
		}
		vr.end_struct_member();
	}
	vr.end_struct();

	// Suppose the Value Reader keeps track of what MemberIds have been processed.
	// Then, when begin_struct_member would normally return false indicating no more members
	// we could:
	//   1. Look for an unprocessed MemberId that is DISCARD, and return indicating discard.
	//   2. Look for an unprocessed MemberId that is USE_DEFAULT, and return true.
	//      A subsequent read_ would return a default value.
	//   3. Strings can be trimmed or discarded by passing the member id.
	const MemberHelper helper = ???;  // This should use DynamicType.
	vr.begin_struct(helper); // Resets set of processed member ids at this nesting level.
	XTypes::MemberId member_id;
	ResultType result;
	while ((result = vr.begin_struct_member(member_id) == OK) {
		switch (member_id) {
			// For strings, mention the member_id so it can be trimmed or discarded.
			vr.read_string(some_string, member_id);
		}
		vr.end_struct_member();
	}
	if (result == DISCARD) return DISCARD;
	vr.end_struct();
	return OK;
 
	// Sequences are read as follows
	vr.begin_sequence();
	while (vr.elements_remaining()) {
		vr.begin_element();
		// Do stuff.
		vr.end_element();
	}
	vr.end_sequence();

	// The call to begin_sequence could check if it is a struct member and initialize the ValueReader with the appropriate Try Construct parameters.  We would need to error out at the correct point.

	// Suppose the ValueReader was initialized with the DynamicType of top-level type it is parsing.
	// begin_struct would push this onto a stack if the stack was empty.  Otherwise, begin_struct
	// would select the DynamicType for a nested struct and push it onto the stack.
	// The top of the stack would be used for member name processing so that it would not be passed in.
	// Basically, MemberHelper is replaced with DynamicType and managed internally by the ValueReader.

* Update the ValueReader interface, JsonValueReader, and vread and writes tests so that:
  * They support all of TryConstruct.
  * They support final, appendable, and mutable.
  * They iterate over the Json stream once.
  * They initialize every member of the C++ object (once).

## Consolidate ValueReader, ValueWriter, and Serializer

It might be good to split Serializer into two classes:  one for writing and one for reading.  However, this is not strictly necessary.

* Implementation options
  * Serializer implements ValueReader and ValueWriter.  This is not recommended as ValueReaders and ValueWriters will probably maintain additional state that affects the stream.
  * Create two new classes (X)CdrValueReader and (X)CdrValueWriter that dispatch into a Serializer.
* Test:  vread/vwrite with a Serializer should yield the same results as the existing marshaling code.
* Benchmark:  The difference between using the marshaling code and vread/vwrite is performance.  Vread/vwrite use virtual dispatch while the marshaling code can be optimized against the Serializer.  Do a microbenchmark comparing the performance of the marshaling code to the vread/vwrite code.
* Convert the marshal generator to use (X)CdrValueReader and (X)CdrValueWriter to take advantage of the TryConstruct support.
  * It should look very similar to the code that uses ValueReader and ValueWriter, i.e., just different type names.
  * Update DataReaderImpl_T to use the (X)CdrValueReader.  This completes support for TryConstruct in static DataReaders.
  * Update Recorder if necessary.
  * Update DataWriterImpl_T t use the (X)CdrValueWriter.
  * Update Replayer if necessary.
* Remove MetaStruct

## Write generic vread/vwrite functions in terms of DynamicData, ValueReader, and ValueWriter

The signatures would be something like void `vwrite(ValueWriter& vw, const DynamicData& value)` and `bool vread(ValueReader& vw, DynamicData& value)`.
* Write generic vread and vwrite functions.
  * Here’s some pseudo code to get you thinking:

        void vwrite(ValueWriter& vw, const DynamicData& value)
        {
          DynamicType dt = value.get_type();
          switch (dt.kind()) {
          case TK_STRUCTURE: {
            vw.begin_struct();
            for (member in dt) {
            vw.begin_struct_member(member);
            switch (member.type()) {
            case TK_STRING:
              vw.write_string(value.get_string(member));
              break;
             }
	     vw.end_struct_member();
             }
           }
          break;
          // More cases.
          }
        }

* With these functions, there are three ways to serialize/deserialize C++ objects (1) marshaling code, (2) vread/vwrite with a Serializer, and (3) generic vread/vwrite with a Serializer.  Perform a microbenchmark to understand the performance difference between the three to determine if support for one or more of them can be dropped.  Generic vread/vwrite can be tested with DynamicDataImpl or DynamicDataAdapter.
  * Generic vread/vwrite give users the ability to not generate marshaling code or type-specific vread/vwrite.  This represents a speed-size tradeoff where we expect generated type-specific code to outperform the generic code at the cost of larger binaries.  However, we can use this technique to understand the tradeoffs both ways.

## Convert Observer to IDL and DynamicData

* Convert Observer.h to IDL.
  * Replace the void* data with DynamicData.
  * Remove the ValueDispatcher member.
* This will allow Observer to be used with Java.

## Decide on interface(s) for language bindings (Java, Python, node, OpenDDS#)

* Theoretically, we will have enough machinery at this point for a dynamically typed language to convert samples back and forth.  The major decision is whether or not to use C++ objects or DynamicData.
* The choices are not mutually exclusive.  That is we can support both and an implementation can choose how they would like to interact with OpenDDS.  However, using C++ objects requires that we maintain additional support.
* Overview of team discussion
  * Language bindings fall into one of two approaches with respect to handling samples.
    * The first approach wraps a C++ object and exposes it in the target language.  Conceptually, a get retrieves from the C++ object and a get get’s from the C++ object.  When it is time to write, the C++ object is passed to the OpenDDS APIs.  We currently don’t know of a binding that works this way.
    * The second approach copies between C++ objects and native objects.  Both Java and node work this way.
  * DynamicData presents another alternative instead of using C++ objects.
  * Another dimension is the use of IDL or not.
  * Thus, all possible combinations are: 

| IDL | Wrap or Copy | C++ or DynamicData| |
|-----|--------------|-------------------|-|
| Yes | Wrap         | C++               | Discouraged due to context switching. |
| Yes | Wrap         | DynamicData.      | Doesn’t make sense to use IDL and wrap a DynamicData. |
| Yes | Copy         | C++               | Java, node. |
| Yes | Copy         | DynamicData       | Doesn’t make sense to use IDL and copy to DynamicData. |
| No  | Wrap         | C++               | Need IDL for C++. |
| No  | Wrap         | DynamicData       | Discouraged due to context switching. |
| No  | Copy         | C++               | Need IDL for C++. |
| No  | Copy         | DynamicData       | Now possible. |

  * Node uses ValueDispatcher.  We should see if there is overlap with Java codegen where we could generate less code and rely more on ValueDispatcher.  In general, can we make the codegen and support more generic to make writing language bindings for statically typed languages easier?  Can we make an API for language bindings using IDL?
  * It may make sense to convert the node bindings to use DynamicData so that IDL is not required at all.
  * It is up to Fred to determine if Python would benefit from using IDL.
* The hub of this support is the ValueDispatcher interface which has functionality for dynamically allocating a sample, deleting a dynamically allocated sample, reading/writing with ValueReader/ValueWriter through a void pointer, and registering, writing, unregistering, and disposing instances through a void pointer.  TypeSupport implements this class for concrete types.
 * I’ll use the node bindings as an example.  Here is how the node bindings write a sample:
   * Get the ValueDispatcher.
   * Allocate a new sample.
   * Use the read method and a ValueReader to convert the native type to a C++ object.
   * Write.
   * Cleanup.
* If ValueDispatcher is removed, then everything must go through the DynamicData interface.
  * The bindings must create DynamicTypes, DynamicDataWriters, and DynamicDataReaders.  To write a sample, they create a DynamicData, populate it, and write it.  The read a sample, they read and then convert the DynamicData to the native type.
  * Removing ValueDispatcher is that much less code we need to support.
  * I think the major concern is performance so the profiling results from previous steps should inform our decision.  If vread/vwrite with DynamicData is comparable to the type specific ones, then ValueDispatcher can be removed and users will be forced to use DynamicData.  The users can implement the conversion by defining ValueWriters and ValueReaders or they can interact with DynamicData directly.
  * Removing ValueDispatcher means that the node bindings will need to be updated.  Python and OpenDDS# may need to make a similar adjustment. 

## Support TryConstruct for DynamicDataReaders

This is necessary because TryConstruct needs to be evaluated to see if the sample should be dropped.
* Implementation options
  * Option 1
    * Construct an (X)CdrValueReader from the XCDR buffer.
    * Create a do-nothing implementation of ValueWrapper.
    * Attempt to vread into the ValueWrapper.  If it fails, then the sample cannot be deserialized and/or TryConstruct failed.
  * Option 2
    * Construct the ValueWrapper from the XCDR buffer.
    * Create a ValueWriter that does nothing.
    * Attempt to vwrite into the ValueWriter.  If it fails, then the sample cannot be deserialized and/or TryConstruct failed.
  * Option 3 (selected)
    * Construct an (X)CdrValueReader from the XCDR buffer.
    * Write a new algorithm similar to generic vread that checks the buffer for well-formedness and discard behavior.
      * When deserializing to a C++ object, the XCDR buffer is checked for
        * Mutability:  final vs. appendable vs. mutable
        * Try Construct:  discard, trim, default
        * Must understand is set on an unknown parameter
        * Bounds:  strings, sequences, arrays, etc. are properly situated within the buffer
      * When checking the buffer
        * Mutability:  final vs. appendable vs. mutable
        * Try Construct:  Discard
          * Trim and default can be deferred until the user asks for them.
        * Must understand is set on an unknown member
        * Bounds:  strings, sequences, arrays, etc. are properly situated within the buffer
* Write a test with a DynamicDataReader to show the TryConstruct check is being performed.

## Allow using `DynamicData` in Java

Currently `DynamicData.idl` isn't included in the Java build and adding it causes idl2jni to fail because valuetypes aren't implemented.

## Summary

This work would reduce the cost of maintenance by standardizing on certain interfaces (ValueReader, ValueWriter, DynamicType, and DynamicData) and eliminating duplicate code.  It ensures that XType-related concerns are implemented or conscientiously ignored throughout the serialization and deserialization code.  It explores the following dimensions of serialization:

|                     | Concrete Object   | Abstract Object |
|---------------------|-------------------|-----------------|
| Concrete Serializer | Marshal generator | Unexplored but possible:  templatize the generic vread/vwrite methods. |
| Abstract Serializer | vread/vwrite.     | Generic vread/vwrite |

To summarize

* ValueReader, ValueWriter, DynamicType, and DynamicData are the foundational interfaces for serialization and dynamic/reflective value access.
* Content-filter and multi-topic are implemented in terms of DynamicData for consistency between static and dynamic types.
* Serializer implements ValueReader/ValueWriter so that it can be used with vread/vwrite.
* XTypes concerns like mutability and TryConstruct are embedded in ValueReader/ValueWriter.
* Generic vread/vwrite functions can be used to explore serialization without generated code.
* Design for deserializing should traverse stuff once where stuff collectively is C++ representation, the schema, and the serialized representation.

# GitHub Issues Related to XTypes and DynamicData

* [IDL struct inheritance support](https://github.com/OpenDDS/OpenDDS/issues/4143)
* [Make use of IDL to C++11 1.4 2-arg union member setters in opendds_idl-generated code](https://github.com/OpenDDS/OpenDDS/issues/3971)
* [Nested mutable structs are set multiple times to default during deserialize](https://github.com/OpenDDS/OpenDDS/issues/3780)
* [TypeConsistencyEnforcementQosPolicy doesn't use TypeConsistencyKind](https://github.com/OpenDDS/OpenDDS/issues/3762)
  * What IDL feature do we need to enable this?  Bitbound for enums.
* ["map" support for IDL](https://github.com/OpenDDS/OpenDDS/issues/3236)
* [Demarshal problem when using @appendable and types evolve](https://github.com/OpenDDS/OpenDDS/issues/2946)
* [Behavior of create_topic with calling it multiple times with the same topic_name](https://github.com/OpenDDS/OpenDDS/issues/2064)
* [Support for unions in Content-Filtered Topic](https://github.com/OpenDDS/OpenDDS/issues/1113)

# Issues from JIRA
* 834 Fix DynamicData Issues From opendds-monitor Test App Updates
* 814 Extend DynamicResponse Test
* 813 Revisit the get_*_value methods in DynamicDataImpl
* 808 MultiTopic for DynamicData
* 800 Test DynamicDataImpl in the XCDR Test
* 798 Factor out Common Enum/Bitmask Bounds Checks in DynamicDataXcdrReadImpl
* 797 Support Try Construct in DynamicDataXcdrReadImpl
* 796 Support Missing Values in DynamicDataXcdrReadImpl
* 753 Use DynamicDataImpl for both readers and writers
* 746 Investigate Efficiency of DynamicData key_less_than 
* 745 Change DynamicDataImpl to use lazy initialization again
* 728 Consolidate handling of bitmask types in DynamicDataImpl
* 727 Add XCDR1 support for DynamicDataImpl (possibly)
* 725 Fix long double issue of DynamicDataImpl
* 754 Integrate DynamicData Writes (in monitor)
