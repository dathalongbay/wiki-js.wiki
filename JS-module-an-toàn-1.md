## truyền global var cho closure mà không lo lắng biến global bị thay đổi . 
```
var global = 'Hello, I am a global variable :)';

(function (a) {
  // We keep these variables private inside this closure scope

  var myGrades = [93, 95, 88, 0, 55, 91];

  var average = function() {
    var total = myGrades.reduce(function(accumulator, item) {
      return accumulator + item}, 0);

    return 'Your average grade is ' + total / myGrades.length + '.';
  }

  var failing = function(){
    var failingGrades = myGrades.filter(function(item) {
      return item < 70;});

    return 'You failed ' + failingGrades.length + ' times.';
  }
  console.log(a);
  a = 1;

  console.log(failing());
  console.log(a);
}(global));

// 'You failed 2 times.'
// 'Hello, I am a global variable :)'

 console.log(global);
```