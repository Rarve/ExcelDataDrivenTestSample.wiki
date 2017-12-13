This is just a sample of Excel data test driven NUnit project with parallelizing test cases.

To allow test cases to run in parallel. Add this to Properties/AssemplyInfo.cs
`[assembly: Parallelizable(ParallelScope.All)]`


And this to the test fixure

`    [TestFixture]`
    `[Parallelizable(ParallelScope.All)]`
    `public class BaseTest`