A temporary page for random observations that may or may not be worthwhile looking into:

> Most operations performed with Vulkan, like draw commands and memory operations, are asynchronously executed by submitting them to a VkQueue.

That looks like a job for async/await if I have ever seen any, it would significantly simplify the usage. Might be a good idea to write a custom scheduler to optimize for our use case? ~harumph