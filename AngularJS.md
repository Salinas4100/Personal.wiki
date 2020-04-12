# Delay() en AngularJS
----------------------
<body>

  <div ng-app="myApp" ng-controller="myCtrl">
<p>Today's welcome message is</p>
<h1>{{myHeader}}</h1>

  </div>
<script>
  var app = angular.module("myApp" , []);
  app.controller("myCtrl", function($scope, $timeout){
    $scope.myHeader = "Hello World";
    $timeout(function(){
$scope.myHeader = "how are you today";
    },5000);
  });
</script>
</body>

# Inerval en AngularJS
-----------------------------
<body>

  <div ng-app="myApp" ng-controller="myCtrl">
<p>Today's welcome message is</p>
<h1>{{myDate}}</h1>

  </div>
<script>
  var app = angular.module("myApp" , []);
  app.controller("myCtrl", function($scope, $interval){
    $scope.myDate = new  Date().toLocaleTimeString();
    $interval(function(){
$scope.myDate = new Date().toLocaleTimeString();
    },1000)
  });
</script

# Create a servide
<body>

<div ng-app="myApp" ng-controller="myCtrl">
<p>The hexa value is</p>
<h1>{{myHex}}</h1>

</div>
<script>
 var app = angular.module("myApp" , []);
 app.service("miHexagesimal", function(){
   this.myFunct = function(x){
     return x.toString();
   }
 });
 app.controller("myCtrl", function($scope, miHexagesimal){
   $scope.myHex = miHexagesimal.myFunct(255);
 });

</script>
</body>

# custom filter and service
<div ng-app="myApp" ng-controller="myCtrl">
<p>Use a filter when displaying the array</p>
<ul>
  <li ng-repeat="x in accounts">{{x | myFormat}}</li>
</ul>
</div>
<script>
 var app = angular.module("myApp" , []);

app.controller("myCtrl", function($scope){
$scope.accounts = [100,200,300]
});
app.service("myservice", function(){
  this.myFunct = function(x){
    return x.toString(16);
  }
});
app.filter("myFormat", ["myservice", function(myservice){
return function(x){
  return x = myservice.myFunct(x);
};
}]);
</script