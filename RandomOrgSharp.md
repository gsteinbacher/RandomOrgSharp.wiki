This is a C# library which will obtain random values from random.org. You can learn more about random.org here. RandomOrgSharp utilizes the new JSON-RPC 2.0 API provided by random.org.

As of this date the project is pre-release.

### Here are some features and functionality that are currently implemented:

## Implementation of all methods provided by random.org

Both Basic Methods and Digital Signing methods will be supported. The Digital Signing methods are abstracted away so that within the library you indicate that you want to verify the originator passing true into the parameters.  For example, if you want to get a list of random integers you will call `GenerateIntegers()` and pass in a parameters indicating you want to verify the originator. The RandomOrgSharp library will call the Digital Signed version of the `generateIntegers` method and then call `verifySignature ` before returning the results back to the client.  There is samples included which shows one way this can be implemented

## random.org emulator

Often times during my testing I would run out bits long before my 24 hours was up. So I wrote an emulator that returns similar values as random.org. This allows me to run tests all day long without making calls to random.org. Since this emulator is part of the library this will be available to you as well. It provides the ability to test all possible outcomes by having control over the returned results, including outcomes that are difficult to reproduce when calling random.org. For example, to test the resiliency of your code, you can use the emulator to simulate an error being returned from random.org.

## Support for localization

All strings will be stored in a resource file, including the error messages returned from random.org. This will provide easy support to localize the strings. Only the English translation will be provided out-of-the-box but additional languages can be added. Anyone who wishes to provide additional language support is welcome to submit their changes for review.


### Here are a list of features and functionality that I am looking to implement in the future:

## Enumerators for each method

This will allow you to retrieve random values an undetermined number of times. The enumerators will handle calling random.org the minimal number of times (by requesting as many items as possible in one request) and then passing these values back to the client one at a time for each call to the enumerator.

## Support for dependency injection

The library is written to support dependency injection. It will be DI independent. This also makes it easier to unit test the library since mocks can be easily injected into each component.  I will be providing samples that use DI.

## Samples

Sample code will be included. These samples will entail using the library with a DI container (probably Unity) and samples not using a DI container.

There is already a set of sample code that can be used which provides a wrapper around the abstract method calls.  These wrappers provide an example of how to create request commands and response handlers without using dependency injection.  The samples are robust enough you can use them in your own code if you wish, tweak them to your own use, or use them as samples only.

## Unit and functional testing

All code will be supported by both unit tests and functional tests. Code coverage will be more than 90%.

