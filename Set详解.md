用于存储无序(存入和取出的顺序不一定相同)元素，值不能重复

> 维护人员：**Lee**  
> 创建时间：2018-05-09

### HashSet 处理重复元素的规则
- 1. hashCode() && 2.equals()

> hashCode会返回每个对象特有的序号（依据对象的内存地址计算）

### hashCode 相同，equals() 为false 的值如何存储

> HashSet：通过hashCode值来确定元素在内存中的位置。一个hashCode位置上可以存放多个元素。

在同样的 hash 值下顺延（hash桶）

### TreeSet 自然排序
- Comparable

### LinkedHashSet 插入顺序
