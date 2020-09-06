Welcome to the VE wiki!

<HEAD><meta name="viewport" content="width=device-width, initial-scale=1.0">
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/4.5.0/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.5.1/jquery.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/popper.js/1.16.0/umd/popper.min.js"></script>
  <script src="https://maxcdn.bootstrapcdn.com/bootstrap/4.5.0/js/bootstrap.min.js"></script>
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.4.1/jquery.min.js"></script>
<link rel="stylesheet" href="https://code.jquery.com/mobile/1.4.5/jquery.mobile-1.4.5.min.css"/>
<script src="https://code.jquery.com/jquery-1.11.3.min.js"></script>
<meta http-equiv="Content-Type" content="text/html; charset=UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale = 1.0, maximum-scale = 1.0, user-scalable=no"/>
<script src="http://code.jquery.com/jquery-1.7.2.min.js"></script>
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/4.7.0/css/font-awesome.min.css">
    <script src="http://code.jquery.com/ui/1.8.21/jquery-ui.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jqueryui-touch-punch/0.2.3/jquery.ui.touch-punch.min.js"></script>
</head>
<html>
<style>#mouseache1-drag{ cursor: move; /* fallback if grab cursor is unsupported */
    cursor: grab;
    cursor: -moz-grab;
    cursor: -webkit-grab;
}input[type=file]{    color:transparent;}#mouseache1-dragged{pointer-events:none}

</style>
<body id="bg">
<div><input type="file" onchange="myFunction(event)"style="position:relative;left:41%" ><label></label></div><br><br>
<div id="staged"class="text-center rows "style="visibility:visible;width:100%;"><h1 class="col"id="text"style="font-size:20px">Image will be displayed here!</h1>
<img id="stage" src=""style="visibility:hidden"width="100"alt=" Please select an image"
class="col-md-9"class="mx-auto d-block"></div>
<div id="mstage" style="position:relative;left:0%;border:1px solid ;width:100%;background:white;height:40px"class="container col fixed-bottom">
<img src="https://www.facetache.com/images/draggable/mo6.f0beaed7.png"height="30px"id="mouseache1"style="position:relative"ondragstart="myAppend()">
</div>
<script>
function myFunction(event) {
  $("#stage").attr("src",URL.createObjectURL(event.target.files[0]))
  $("#stage").css("visibility","visible")
document.getElementById("text").innerHTML="";
  $("#staged").css({"height":"550px","padding-top":"0px","padding-bottom":"0px"})
 }$("#mouseache1").draggable()
 function myAppend(e){
 
 $("#mouseache1").clone().appendTo("#mstage");
 
 }
 </script>
</body>
</html>
