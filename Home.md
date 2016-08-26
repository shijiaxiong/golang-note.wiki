# Welcome to the golang-note wiki!
###指针做参数传递
对于model中的数据一般返回指针，接收处可以对判断指针是否为空；如果是返回struct，判断是否为空时则需要对返回值中的数值挨个做判断。
***
###使用map去重后数据会乱序的问题
场景： 在取出数据库中的值后，通过其中的某个字段进行去重，不使用group by，要在服务端进行去重。
>1. 首先构造map，以要排序的值为key,取出的raw为value
>2. 构造数组对map的key进行排序,sort
>3. 以数组中值的顺序,取出map中的值排序

```
myMap := map[string]myStruct{}
for sqlRows.Next() {
	if err := sqlRows.Scan(&id, &name,&needSort); err != nil {
		return nil, err
	}
	myStruct := MyStruct{
		ID:id,
		Name:name.String,
		NeedSort:needSort.String,
	}
	myMap[needSort.String] = myStruct
}

// 使用数组排序Key,再根据有序的key去取map中的值
sorted_keys := make([]string, 0)
for key, _ := range myMap {
	sorted_keys = append(sorted_keys, key)
}
sort.Strings(sorted_keys)

var myStructs []MyStruct
for _, value := range sorted_keys {
	myStructs = append(myStructs, myMap[value])
}
```