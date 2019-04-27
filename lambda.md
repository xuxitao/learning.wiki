第一次用github记录东西。
学习cboard的过程中发现大量使用了java8的lambda表达式和stream。以前没接触过，学习一下。
stream是什么
参考资料：https://www.ibm.com/developerworks/cn/java/j-lo-java8streamapi/index.html
表面意思是流，但是和以往接触过的io流，实时大数据流完全不同（这个地方待考究），这个是对java集合框架的增强，专注于对集合对象进行各种非常便利的，高效的聚合操作或者大批量数据操作。
stream提供串行和并行两种方式进行聚合操作，并行能够充分利用多核处理器的优势，使用fork/join来拆分任务和加速处理过程。
