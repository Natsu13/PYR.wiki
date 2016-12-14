##Simple Class construction
```
class Test {
   variabel = 1;

   function _init(){
      self.variabel = 5;
   }

   function test(){
      print("test");
   }
}
```
All defined variables in class is static you can manipulate it like this

`Test.variable = 8;`

When you create instance from Class this instance use the static variable until you set your own value


Create new instance of Test

`t = new Test();`

After you create new instance then the instance automatically call _init function


For example here is simple open Window and Move rectangle inside http://pastebin.com/dbTvAhXh