```javascript
/* ES5 */
var functionShouldResolve = false;

// The function that will take long...
var iWillTakeLong = new Promise(
    function (resolve, reject) {
      setTimeout(function(){
            console.log("I took long...");
            if (functionShouldResolve)
              resolve();
            else
              reject("This is the reason");
      },3000);
    }
);

// call our promise
var myPromise = function () {
    iWillTakeLong
        .then(function () {
            console.log("The function took long!");
        })
        .catch(function (reason) {
            console.log("It failed and this is the reason: "+reason);
        });
};

myPromise();