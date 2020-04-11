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