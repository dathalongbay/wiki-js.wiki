```
function thuc_day(viecnaodo){
    viecnaodo();
}

function danh_rang(viecnaodo){
    viecnaodo();
}

function di_an_sang(viecnaodo){
    viecnaodo();
}

// Code không tối ưu
function main(){
    thuc_day(function(){
      danh_rang(function(){
        di_an_sang(function(){
          console.log('OMG!!!!');
        });
      });
    });
}
```

### code lại cho dễ hiểu hơn

```
function do_task_1(callback) {
   callback();
}

function do_task_2(callback) {
   callback();
}

function do_task_3(callback) {
   callback();
}

do_task_1(function() {
    do_task_2(function(){
        do_task_3(function(){
             console.log("done task");
        });
    });
});
```

bản chất là khi gọi do_task_1();
chúng ta truyền vào trong 1 đối số là 1 hàm vô danh 
khi do_task_1() được chạy xong nó sẽ gọi đến callback chính là hàm vô danh này
ở đây thực chất là phép thế chỗ 👍 để callback function tự gọi đến chính nó self invoking function 
```
do_task_2(function(){
        do_task_3(function(){
             console.log("done task");
        });
})()
```

nếu chúng ta viết  
do_task_1(); nhưng truyền đối số là do_task_2() vào   
thì khi run callback nó sẽ là do_task_2()(); sẽ bị sai còn nếu chỉ viết là do_task_2 thì nó không hiểu đây là   
1 function trong js nên nó không chạy được  
do đó chúng ta phải truyền 1 function(){} vào sau đó mới gọi đến các task phía sau bên trong hàm vô danh này .   






