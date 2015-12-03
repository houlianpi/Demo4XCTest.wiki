# Something About Ruby
*   ruby由matz（松本行弘）于1993年开始编写，1995开始发布。
*   松本行弘对语言有自己独到的见解。具体可以参考他写的书[《松本行弘的程序世界》](http://book.douban.com/subject/6756090/)和[《未来的代码》](http://book.douban.com/subject/24536403/)

### Ruby语法

#### 方法定义

```ruby
def fact(n)
  if n == 1
    1
  else
    fact(n-1) * n
  end
end

puts fact 5

```

```
注意：
> 定义函数的方式
> 所有的方法都有返回值
```

#### 条件语句相关

```ruby
if ! tweets.empty?
  puts "Timeline:"
  puts tweets
end

wrong way
```

```ruby
unless
***
 tweets.empty?
  puts "Timeline:"
  puts tweets
end
```

```ruby
unless tweets.empty?
  puts "Timeline:"
  puts tweets
else
  puts "No tweets found - better follow some people!"
end

wrong way
```

```ruby
￼
if tweets.empty?
  puts "No tweets found - better follow some people!"
else
  puts "Timeline:"
puts tweets
end
```

```ruby
fail "Password too short" if password.length < 8
fail "No user name set" unless username
```

### "?"和"!"

``` user.signed_in? ``` ? 表示返回值为布尔值
``` test.sort ``` 和 ``` test.sort! ``` 有区别


### "<<"

```  "" << "test" << "noting" ```
``` [] << "test"  ```

数组和字符串都可以使用"<<"进行追加，把"<<"符号理解为加进去，搞进去，干进去等就好了

### 关于方法的参数

```ruby
def test_method
  "test"    
end
puts test_method

def hello(who)
  "hello,#{who}!"
end
puts hello("MiJun")
puts hello "MiJun"
```

### 循环的几种方式

```ruby
words = ['Had', 'eggs', 'for', 'breakfast.']
words.each { |word| puts word }

￼
words.each do |word|
  backward_word = word.reverse
  puts backward_word
end
```

### 不要想当然

```ruby
"" -> true
0  -> true
[] -> true


arr = []
arr[1]
```