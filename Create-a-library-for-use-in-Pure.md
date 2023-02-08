A library is just any regular C# Net 7 DLL.

Create a static class named `Main` - all static members will be available globally when using `Import()` in Pure. By default, when importing in Pure, all namespaces of the DLL module containing public classes will be imported.