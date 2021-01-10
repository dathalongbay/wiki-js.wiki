Welcome to the wiki-js wiki!

[Link demo](https://docs.github.com/en/free-pro-team@latest/github/writing-on-github/working-with-advanced-formatting)

| Command | Description |
| --- | --- |
| git status | List all new or modified files |
| git diff | Show file differences that haven't been staged |

```
const demo = new Promise(function (resolve, reject) {

    setTimeout(function (){
        // t random tu 1 den 10
        let t = Math.floor((Math.random() * 10) + 1);
        if (t >= 5) {
            resolve(t);
        } else {
            reject(t);
        }
    }, 3000);
});

demo.then(
    function (t) {
        console.log("em da thi do . diem bai thi cua em la : " + t);
    }, function (t) {
        console.log("em da thi truot . thi lai vao tuan sau : "  + t);
    }
);
```

![](https://dathalongbay.github.io/wiki-js/Normal-2009-Chevrolet-Spark-LT-0-8-MT-20170513050836412.jpg)


