Welcome to the angularjs-doc wiki!

### 1. How to deal with $http in loop:
`angular.forEach(items,function(item){`

`$http({method:***,url:***}).`

  `success(function(data,status){`

     //here use the item

`}).`

`error((function(data,status){`
 
`});`

`});`

 
2.Use ng-class to control the attribute
Html:
<tr ng-repeat="person in people" ng-class="rowClass(person)">
            <td>{{ person.name }}</td>
</tr>
Js:
$scope.rowClass=function(person){
    return person.***   // bob
}
Css:
Then define .bob in css file

3.js hoist
变量提升：只是提升变量的声明，并不会把赋值也提升上来；  在写js code 的时候，应该把变量放在函数级作用域的顶端
var v='Hello World';             
(function(){
    alert(v);
    var v='I love you';
})()  
会报错
                               
函数提升：只能提升函数声明
function myTest(){
    foo();
    function foo(){
        alert("我来自 foo");
    }
}
myTest();
成功

function myTest(){
    foo();
   var foo =function foo(){
        alert("我来自 foo");
    }
}
myTest();
报错


4.agile：
“As a [persona], I want to [do something] so that I can [derive a benefit]”

Advantage:  From my perspective – as someone who’s recently moved over from the client/Product Owner role – the biggest advantage is that user stories don’t make you think about how something will be implemented; instead they focus on the who and the why. This lets clients/commissioners/Product Owners bring their expertise to bear on defining the who and the why, and lets designers and developers bring their expertise to bear on the how.
In this way, user stories create a common ground where everyone involved can meet to have a conversation

### 5.angularjs optimization

* bind once

`<li ng-repeat="info in ::Profile.ChangeInfo">`

    <p> {[{::info.Message}]} </p>

`</li>`
### 6.js空值判断
在 JavaScript 里，不为空 "" 的字符串、不为 0 的数字、不为 null 的对象、不为 undefined 的对象属性、布尔型 true，单独作为判断式里的一个表达式时 JavaScript 通通认定为真（true），反之则为假（false）。