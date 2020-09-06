
<!DOCTYPE html><html lang="en"><head>  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/4.5.0/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.5.1/jquery.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/popper.js/1.16.0/umd/popper.min.js"></script>
  <script src="https://maxcdn.bootstrapcdn.com/bootstrap/4.5.0/js/bootstrap.min.js"></script><title>Tic-Tac-Toe Game</title></head><style>
    #i{visibility:hidden;}
#div1{align:center;}#bt{visibility:hidden;}
h4{color:red;}
#b{background-color:green;color:yellow;}
#b:hover{cursor:pointer;}
#y{background-color:black;color:green;}
h2{color:yellow;}
#u{background-color:black;color:red;}
#loginform{background-color:black;color:red;text-align:center;}
#log{background-color:green;color:yellow;}
#log:hover{cursor:pointer;}
#logi{color:blue;}
#c{background-color:green;color:yellow;}
#c:hover{cursor:pointer;}
#dbva{color:red;visibility:hidden;}
#c8{color:red;visibility:hidden;}
#u::placeholder{color:white;}
#y::placeholder{color:white;}#y{background-color:black;}
h2{color:yellow;}
#u{background-color:black;color:red;}
#loginform{background-color:black;color:red;
text-align:center;}
#log{background-color:green;color:yellow;}
#log:hover{cursor:pointer;}
#log:hover{color:pink;background-color:red;}
#u::placeholder{color:white;}
#y::placeholder{color:white;}
#ox{visibility:hidden;}
#vasu{animation:myc 5s infinite;text-shadow:3px 1px 2px green;}
@keyframes myc{
0%{color:red;}
50%{color:yellow;}
100%{color:blue;}
150%{color:yellow;}
200%{color:red;}
}
#b:hover,#c:hover{background-color:yellow;color:green;}#bg{color:yellow;}
#l{height:0px; width:0px;animation-fill-mode: forwards;    display:inline-block;}
@keyframes hm{
from{height:0px;width:0px;}
to{height:300px;width:0px;}
}
@keyframes hf{
from{height:0px;width:0px;left:-100px;}
to{height:300px;width:0px;left:-100px;}
}
@keyframes hl{
from{height:0px;width:0px;left:100px;}
to{height:310px;width:0px;left:100px;}
}
@keyframes vm{
from{height:0px;width:0px;top:-179px;}
to{height:0px;width:310px;top:-179px}
}
@keyframes vf{
from{height:0px;width:0px;top:-282px;}
to{height:0px;width:310px;top:-282px;}
}
@keyframes vl{
from{height:0px;width:0px;top:-78px;}
to{height:0px;width:310px;top:-78px;}
}
@keyframes myhd{
from{height:0px;width:0px;}
to{height:0px;width:0px;}
}
@keyframes df{
from{height:0px;width:0px;left:3px;top:-174px;transform:rotate(46.1deg);border:3px solid blue;}
to{height:0px;width:345px;left:3px;top:-174px;transform:rotate(46.1deg);border:3px solid blue;}
}
@keyframes dl{
from{height:0px;width:0px;left:0px;top:-178px;transform:rotate(-46.1deg);border:3px solid blue;}
to{height:0px;width:345px;left:0px;top:-178px;transform:rotate(-46.1deg);border:3px solid blue;}
}
</style>
<body>
<div class="container-fluid">
<div id="loginform" >
<div id="logi" class="text-danger  ">
<h1>Sign In </h1><br>
<div class="border border-primary"></div><br>
<div style="height:145px;">
<h3 class="text-center text-muted ">Enter Your Name:</h3><br>
<input id="y" class="text-primary border border rounded-sm  w-50 h-25 text-uppercase "onkeydown="myK()" placeholder="PLAYER 1" value="O">
</div>
<div  style="height:145px;" >
<h3 class="text-muted text-center">Enter Your Opponent Name:</h3><br>
<input id="u" onkeydown="myKY()" placeholder="PLAYER 2" class="text-danger text-uppercase border border rounded-sm w-50 h-25" value="X">
</div>
<div >
<button id="log" type="button" class="btn rounded"onclick="starT()">START GAME </button></div>
</div></div>
<div id="ox" class="contianer-fluid  fixed-top" >
<table class="table">
<tr>
<td class="m-3 text-uppercase "><h4 id="o" >Your : O</h4></td>
<td class="float-right text-uppercase "><h4 id="x"  >Other:X</h4></td>
</tr>
</table>
<input id="i" value=1>
<div id="d">
<h4 id="p" class="text-center container mt-n5 text-uppercase">	turn: O</h4>
<div class="container-fluid ">
<table id="bg" align="center" class="table
p-0 text-primary relative-top "style="height:300px;width:300px;">
<tr >
<th id="r1" onclick="myR1()" class="border  p-1 border-danger h-25 w-25 text-center border-left-0 border-top-0 "></th>
<th id="r2" onclick="myR2()"class="border p-1  border-danger h-25 w-25 border-top-0 text-center"></th>
<th id="r3" onclick="myR3()"class="border  p-1 border-danger h-25 w-25 border-right-0 border-top-0 text-center"></th>
</tr>
<tr >
<th id="rr1" onclick="myRR1()" class="border p-1 border-danger h-25 w-25 text-center border-left-0" ></th>
<th id="rr2" onclick="myRR2()"class="border p-1 border-danger h-25 w-25 text-center "></th>
<th id="rr3" onclick="myRR3()"class="border p-1 border-danger h-25 w-25 text-center border-right-0 "></th>
</tr>
<tr >
<th id="rrr1" onclick="myRRR1()"class="border p-1 border-danger h-25 w-25 text-center border-bottom-0 border-left-0"></th>
<th id="rrr2" onclick="myRRR2()"class="border p-1 border-danger h-25 w-25 text-center  border-bottom-0"></th>
<th id="rrr3" onclick="myRRR3()"class="border p-1 border-danger h-25 w-25 text-center border-bottom-0 border-right-0"></th>
</tr>
</table>
</div>
<div class="btn mx-auto d-block fixed-bottom" id="bt" style="width:100%;" >
<div id="b" onclick="myR()" class="btn float-left" style="margin-left: 30px; width: 130px; " >Reset Game</div>
<div id="c" onclick="myS()" class="btn float-right" style="margin-right: 30px; width: 130px;" >Sign Out</div>
<h3 class="d-block mx-auto"id="vasu">Developed By Mr. Vasu Agrawal.</h3>
</div>
</div>
<div id="l"style="background-color:blue;position:relative;top:-310px;border:3px solid blue;border-width:thick;visibility:hidden;"class="mx-auto d-block ">
</div>
<script>
function myR1(){var x=document.getElementById("i").value;var y=document.getElementById("y").value;var u=document.getElementById("u").value;
var r=document.getElementById("r1").innerHTML;
if (r=="" && x<=10){
 if (x=="1"){document.getElementById("r1").style.fontSize="45px";document.getElementById("r1").innerHTML="O";i.value=2;document.getElementById("p").innerHTML="turn : "+u;}
 else if (x=="2"){document.getElementById("r1").style.fontSize="45px";document.getElementById("r1").innerHTML="X";i.value=3;document.getElementById("p").innerHTML="turn : "+y;}
  else if (x=="3"){document.getElementById("r1").style.fontSize="45px";document.getElementById("r1").innerHTML="O";i.value=4;document.getElementById("p").innerHTML="turn : "+u;}
   else if (x=="4"){document.getElementById("r1").style.fontSize="45px";document.getElementById("r1").innerHTML="X";i.value=5;document.getElementById("p").innerHTML="turn : "+y;}
    else if (x=="5"){document.getElementById("r1").style.fontSize="45px";document.getElementById("r1").innerHTML="O";i.value=6;document.getElementById("p").innerHTML="turn : "+u;}
     else if (x=="6"){document.getElementById("r1").style.fontSize="45px";document.getElementById("r1").innerHTML="X";i.value=7;document.getElementById("p").innerHTML="turn : "+y;}
      else if (x=="7"){document.getElementById("r1").style.fontSize="45px";document.getElementById("r1").innerHTML="O";i.value=8;document.getElementById("p").innerHTML="turn : "+u;}
       else if (x=="8"){document.getElementById("r1").style.fontSize="45px";document.getElementById("r1").innerHTML="X";i.value=9;document.getElementById("p").innerHTML="turn : "+y;}
        else if (x=="9"){document.getElementById("r1").style.fontSize="45px";document.getElementById("r1").innerHTML="O";i.value=10;document.getElementById("p").innerHTML="DRAW!";}
        else if (x=="10"){document.getElementById("r1").style.fontSize="45px";document.getElementById("r1").innerHTML="X";}}
 if (document.getElementById("r1").innerHTML=="O" && document.getElementById("rr1").innerHTML=="O" && document.getElementById("rrr1").innerHTML=="O" ){document.getElementById("p").innerHTML=y+ " win!";i.value=12;myLf();}
 if (document.getElementById("r1").innerHTML=="O" && document.getElementById("r2").innerHTML=="O" && document.getElementById("r3").innerHTML=="O" ){document.getElementById("p").innerHTML=y+" win!";i.value=12;myVf();}
 if (document.getElementById("r1").innerHTML=="O" && document.getElementById("rr2").innerHTML=="O" && document.getElementById("rrr3").innerHTML=="O" ){document.getElementById("p").innerHTML=y+" win!";i.value=12;myDf();}

if (document.getElementById("r1").innerHTML=="X" && document.getElementById("rr1").innerHTML=="X" && document.getElementById("rrr1").innerHTML=="X" ){document.getElementById("p").innerHTML=u+" win!";i.value=12;myLf()}
 if (document.getElementById("r1").innerHTML=="X" && document.getElementById("r2").innerHTML=="X" && document.getElementById("r3").innerHTML=="X" ){document.getElementById("p").innerHTML=u+" win!";i.value=12;myVf();}
 if (document.getElementById("r1").innerHTML=="X" && document.getElementById("rr2").innerHTML=="X" && document.getElementById("rrr3").innerHTML=="X" ){document.getElementById("p").innerHTML=u+" win!";i.value=12;myDf();}
}
function myR2(){
var r=document.getElementById("r2").innerHTML;var x=document.getElementById("i").value;var y=document.getElementById("y").value;var u=document.getElementById("u").value;
if (r=="" && x<=10)
{
if (x=="1"){document.getElementById("r2").style.fontSize="45px";document.getElementById("r2").innerHTML="O";i.value=2;document.getElementById("p").innerHTML="turn : "+u;}
 if (x=="2"){document.getElementById("r2").style.fontSize="45px";document.getElementById("r2").innerHTML="X";i.value=3;document.getElementById("p").innerHTML="turn : "+y;}
  else if (x=="3"){document.getElementById("r2").style.fontSize="45px";document.getElementById("r2").innerHTML="O";i.value=4;document.getElementById("p").innerHTML="turn : "+u;}
   else if (x=="4"){document.getElementById("r2").style.fontSize="45px";document.getElementById("r2").innerHTML="X";i.value=5;document.getElementById("p").innerHTML="turn : "+y;}
    else if (x=="5"){document.getElementById("r2").style.fontSize="45px";document.getElementById("r2").innerHTML="O";i.value=6;document.getElementById("p").innerHTML="turn : "+u;}
     else if (x=="6"){document.getElementById("r2").style.fontSize="45px";document.getElementById("r2").innerHTML="X";i.value=7;document.getElementById("p").innerHTML="turn : "+y;}
      else if (x=="7"){document.getElementById("r2").style.fontSize="45px";document.getElementById("r2").innerHTML="O";i.value=8;document.getElementById("p").innerHTML="turn : "+u;}
       else if (x=="8"){document.getElementById("r2").style.fontSize="45px";document.getElementById("r2").innerHTML="X";i.value=9;document.getElementById("p").innerHTML="turn : "+y;}
        else if (x=="9"){document.getElementById("r2").style.fontSize="45px";document.getElementById("r2").innerHTML="O";i.value=10;document.getElementById("p").innerHTML="DRAW!";}
        else if (x=="10"){document.getElementById("r2").style.fontSize="45px";document.getElementById("r2").innerHTML="X";document.getElementById("x").style.color="red";}}
 if (document.getElementById("r1").innerHTML=="O" && document.getElementById("r2").innerHTML=="O" && document.getElementById("r3").innerHTML=="O" ){document.getElementById("p").innerHTML=y+" win!";i.value=12;myVf();}
 if (document.getElementById("r2").innerHTML=="O" && document.getElementById("rr2").innerHTML=="O" && document.getElementById("rrr2").innerHTML=="O" ){document.getElementById("p").innerHTML=y+" win!";i.value=12;myLm();}

if (document.getElementById("r1").innerHTML=="X" && document.getElementById("r2").innerHTML=="X" && document.getElementById("r3").innerHTML=="X" ){document.getElementById("p").innerHTML=u+" win!";i.value=12;myVf()}
 if (document.getElementById("r2").innerHTML=="X" && document.getElementById("rr2").innerHTML=="X" && document.getElementById("rrr2").innerHTML=="X" ){document.getElementById("p").innerHTML=u+" win!";i.value=12;myLm();}
}
function myR3(){
var r=document.getElementById("r3").innerHTML;var x=document.getElementById("i").value;var y=document.getElementById("y").value;var u=document.getElementById("u").value;
if (r=="" && i.value<=10)
{
if (x=="1"){document.getElementById("r3").style.fontSize="45px";document.getElementById("r3").innerHTML="O";i.value=2;document.getElementById("p").innerHTML="turn : "+u;}
 if (x=="2"){document.getElementById("r3").style.fontSize="45px";document.getElementById("r3").innerHTML="X";i.value=3;document.getElementById("p").innerHTML="turn : "+y;}
  else if (x=="3"){document.getElementById("r3").style.fontSize="45px";document.getElementById("r3").innerHTML="O";i.value=4;document.getElementById("p").innerHTML="turn : "+u;}
   else if (x=="4"){document.getElementById("r3").style.fontSize="45px";document.getElementById("r3").innerHTML="X";i.value=5;document.getElementById("p").innerHTML="turn : "+y;}
    else if (x=="5"){document.getElementById("r3").style.fontSize="45px";document.getElementById("r3").innerHTML="O";i.value=6;document.getElementById("p").innerHTML="turn : "+u;}
     else if (x=="6"){document.getElementById("r3").style.fontSize="45px";document.getElementById("r3").innerHTML="X";i.value=7;document.getElementById("p").innerHTML="turn : "+y;}
      else if (x=="7"){document.getElementById("r3").style.fontSize="45px";document.getElementById("r3").innerHTML="O";i.value=8;document.getElementById("p").innerHTML="turn : "+u;}
       else if (x=="8"){document.getElementById("r3").style.fontSize="45px";document.getElementById("r3").innerHTML="X";i.value=9;document.getElementById("p").innerHTML="turn : "+y;}
        else if (x=="9"){document.getElementById("r3").style.fontSize="45px";document.getElementById("r3").innerHTML="O";i.value=10;document.getElementById("p").innerHTML="DRAW!";i.value=12;}
        else if (x=="10"){document.getElementById("r3").style.fontSize="45px";document.getElementById("r3").innerHTML="X";}
				}
 if (document.getElementById("r3").innerHTML=="O" && document.getElementById("rr3").innerHTML=="O" && document.getElementById("rrr3").innerHTML=="O" ){document.getElementById("p").innerHTML=y+" win!";i.value=12;myLl()}
if (document.getElementById("r1").innerHTML=="O" && document.getElementById("r2").innerHTML=="O" && document.getElementById("r3").innerHTML=="O" ){document.getElementById("p").innerHTML=y+" win!";i.value=12;myVf()}
if (document.getElementById("r3").innerHTML=="O" && document.getElementById("rr2").innerHTML=="O" && document.getElementById("rrr1").innerHTML=="O" ){document.getElementById("p").innerHTML=y+" win!";i.value=12;myDl();}

 if (document.getElementById("r3").innerHTML=="X" && document.getElementById("rr3").innerHTML=="X" && document.getElementById("rrr3").innerHTML=="X" ){document.getElementById("p").innerHTML=u+" win!";i.value=12;myLl()}
if (document.getElementById("r1").innerHTML=="X" && document.getElementById("r2").innerHTML=="X" && document.getElementById("r3").innerHTML=="X" ){document.getElementById("p").innerHTML=u+" win!";i.value=12;myVf()}
if (document.getElementById("r3").innerHTML=="X" && document.getElementById("rr2").innerHTML=="X" && document.getElementById("rrr1").innerHTML=="X" ){document.getElementById("p").innerHTML=u+" win!";i.value=12;myDl();}
}
function myRR1(){
var r=document.getElementById("rr1").innerHTML;var x=document.getElementById("i").value;var y=document.getElementById("y").value;var u=document.getElementById("u").value;
if (r=="" && i.value<=10)
{
if (x=="1"){document.getElementById("rr1").style.fontSize="45px";document.getElementById("rr1").innerHTML="O";i.value=2;document.getElementById("p").innerHTML="turn : "+u;}
 if (x=="2"){document.getElementById("rr1").style.fontSize="45px";document.getElementById("rr1").innerHTML="X";i.value=3;document.getElementById("p").innerHTML="turn : "+y;}
  else if (x=="3"){document.getElementById("rr1").style.fontSize="45px";document.getElementById("rr1").innerHTML="O";i.value=4;document.getElementById("p").innerHTML="turn : "+u;}
   else if (x=="4"){document.getElementById("rr1").style.fontSize="45px";document.getElementById("rr1").innerHTML="X";i.value=5;document.getElementById("p").innerHTML="turn : "+y;}
    else if (x=="5"){document.getElementById("rr1").style.fontSize="45px";document.getElementById("rr1").innerHTML="O";i.value=6;document.getElementById("p").innerHTML="turn : "+u;}
     else if (x=="6"){document.getElementById("rr1").style.fontSize="45px";document.getElementById("rr1").innerHTML="X";i.value=7;document.getElementById("p").innerHTML="turn : "+y;}
      else if (x=="7"){document.getElementById("rr1").style.fontSize="45px";document.getElementById("rr1").innerHTML="O";i.value=8;document.getElementById("p").innerHTML="turn : "+u;}
       else if (x=="8"){document.getElementById("rr1").style.fontSize="45px";document.getElementById("rr1").innerHTML="X";i.value=9;document.getElementById("p").innerHTML="turn : "+y;}
        else if (x=="9"){document.getElementById("rr1").style.fontSize="45px";document.getElementById("rr1").innerHTML="O";i.value=10;document.getElementById("p").innerHTML="DRAW!";}
        else if (x=="10"){document.getElementById("rr1").style.fontSize="45px";document.getElementById("rr1").innerHTML="X";}}
if (document.getElementById("r1").innerHTML=="O" && document.getElementById("rr1").innerHTML=="O" && document.getElementById("rrr1").innerHTML=="O" ){document.getElementById("p").innerHTML=y+" win!";i.value=12;myLf();}
if (document.getElementById("rr1").innerHTML=="O" && document.getElementById("rr2").innerHTML=="O" && document.getElementById("rr3").innerHTML=="O" ){document.getElementById("p").innerHTML=y+" win!";i.value=12;myVm();}

if (document.getElementById("r1").innerHTML=="X" && document.getElementById("rr1").innerHTML=="X" && document.getElementById("rrr1").innerHTML=="X" ){document.getElementById("p").innerHTML=u+" win!";i.value=12;myLf();}
if (document.getElementById("rr1").innerHTML=="X" && document.getElementById("rr2").innerHTML=="X" && document.getElementById("rr3").innerHTML=="X" ){document.getElementById("p").innerHTML=u+" win!";i.value=12;myVm();}
}
function myRR2(){
var r=document.getElementById("rr2").innerHTML;var x=document.getElementById("i").value;var y=document.getElementById("y").value;var u=document.getElementById("u").value;
if (r=="" && i.value<=10)
{
if (x=="1"){document.getElementById("rr2").style.fontSize="45px";document.getElementById("rr2").innerHTML="O";i.value=2;document.getElementById("p").innerHTML="turn : "+u;}
 if (x=="2"){document.getElementById("rr2").style.fontSize="45px";document.getElementById("rr2").innerHTML="X";i.value=3;document.getElementById("p").innerHTML="turn : "+y;}
  else if (x=="3"){document.getElementById("rr2").style.fontSize="45px";document.getElementById("rr2").innerHTML="O";i.value=4;document.getElementById("p").innerHTML="turn : "+u;}
   else if (x=="4"){document.getElementById("rr2").style.fontSize="45px";document.getElementById("rr2").innerHTML="X";i.value=5;document.getElementById("p").innerHTML="turn : "+y;}
    else if (x=="5"){document.getElementById("rr2").style.fontSize="45px";document.getElementById("rr2").innerHTML="O";i.value=6;document.getElementById("p").innerHTML="turn : "+u;}
     else if (x=="6"){document.getElementById("rr2").style.fontSize="45px";document.getElementById("rr2").innerHTML="X";i.value=7;document.getElementById("p").innerHTML="turn : "+y;}
      else if (x=="7"){document.getElementById("rr2").style.fontSize="45px";document.getElementById("rr2").innerHTML="O";i.value=8;document.getElementById("p").innerHTML="turn : "+u;}
       else if (x=="8"){document.getElementById("rr2").style.fontSize="45px";document.getElementById("rr2").innerHTML="X";i.value=9;document.getElementById("p").innerHTML="turn : "+y;}
        else if (x=="9"){document.getElementById("rr2").style.fontSize="45px";document.getElementById("rr2").innerHTML="O";i.value=10;document.getElementById("p").innerHTML="DRAW!";}
        else if (x=="10"){document.getElementById("rr2").style.fontSize="45px";document.getElementById("rr2").innerHTML="X";document.getElementById("x").style.color="red";}}
if (document.getElementById("r1").innerHTML=="O" && document.getElementById("rr2").innerHTML=="O" && document.getElementById("rrr3").innerHTML=="O" ){document.getElementById("p").innerHTML=y+" win!";i.value=12;myDf();}
if (document.getElementById("r3").innerHTML=="O" && document.getElementById("rr2").innerHTML=="O" && document.getElementById("rrr1").innerHTML=="O" ){document.getElementById("p").innerHTML=y+" win!";i.value=12;myDl();}
if (document.getElementById("r2").innerHTML=="O" && document.getElementById("rr2").innerHTML=="O" && document.getElementById("rrr2").innerHTML=="O" ){document.getElementById("p").innerHTML=y+" win!";i.value=12;myLm();}
if (document.getElementById("rr1").innerHTML=="O" && document.getElementById("rr2").innerHTML=="O" && document.getElementById("rr3").innerHTML=="O" ){document.getElementById("p").innerHTML=y+" win!";i.value=12;myVm();}

if (document.getElementById("r1").innerHTML=="X" && document.getElementById("rr2").innerHTML=="X" && document.getElementById("rrr3").innerHTML=="X" ){document.getElementById("p").innerHTML=u+" win!";i.value=12;myDf();}
if (document.getElementById("r3").innerHTML=="X" && document.getElementById("rr2").innerHTML=="X" && document.getElementById("rrr1").innerHTML=="X" ){document.getElementById("p").innerHTML=u+" win!";i.value=12;myDl();}
if (document.getElementById("r2").innerHTML=="X" && document.getElementById("rr2").innerHTML=="X" && document.getElementById("rrr2").innerHTML=="X" ){document.getElementById("p").innerHTML=u+" win!";i.value=12;myLm();}
if (document.getElementById("rr1").innerHTML=="X" && document.getElementById("rr2").innerHTML=="X" && document.getElementById("rr3").innerHTML=="X" ){document.getElementById("p").innerHTML=u+" win!";i.value=12;myVm();}
}
function myRR3(){
var r=document.getElementById("rr3").innerHTML;var x=document.getElementById("i").value;var y=document.getElementById("y").value;var u=document.getElementById("u").value;
if (r=="" && i.value<=10)
{
if (x=="1"){document.getElementById("rr3").style.fontSize="45px";document.getElementById("rr3").innerHTML="O";i.value=2;document.getElementById("p").innerHTML="turn : "+u;}
 if (x=="2"){document.getElementById("rr3").style.fontSize="45px";document.getElementById("rr3").innerHTML="X";i.value=3;document.getElementById("p").innerHTML="turn : "+y;}
  else if (x=="3"){document.getElementById("rr3").style.fontSize="45px";document.getElementById("rr3").innerHTML="O";i.value=4;document.getElementById("p").innerHTML="turn : "+u;}
   else if (x=="4"){document.getElementById("rr3").style.fontSize="45px";document.getElementById("rr3").innerHTML="X";i.value=5;document.getElementById("p").innerHTML="turn : "+y;}
    else if (x=="5"){document.getElementById("rr3").style.fontSize="45px";document.getElementById("rr3").innerHTML="O";i.value=6;document.getElementById("p").innerHTML="turn : "+u;}
     else if (x=="6"){document.getElementById("rr3").style.fontSize="45px";document.getElementById("rr3").innerHTML="X";i.value=7;document.getElementById("p").innerHTML="turn : "+y;}
      else if (x=="7"){document.getElementById("rr3").style.fontSize="45px";document.getElementById("rr3").innerHTML="O";i.value=8;document.getElementById("p").innerHTML="turn : "+u;}
       else if (x=="8"){document.getElementById("rr3").style.fontSize="45px";document.getElementById("rr3").innerHTML="X";i.value=9;document.getElementById("p").innerHTML="turn : "+y;}
        else if (x=="9"){document.getElementById("rr3").style.fontSize="45px";document.getElementById("rr3").innerHTML="O";i.value=10;document.getElementById("p").innerHTML="DRAW!";}
        else if (x=="10"){document.getElementById("rr3").style.fontSize="45px";document.getElementById("rr3").innerHTML="X";}}
if (document.getElementById("r3").innerHTML=="O" && document.getElementById("rr3").innerHTML=="O" && document.getElementById("rrr3").innerHTML=="O" ){document.getElementById("p").innerHTML=y+" win!";i.value=12;myLl()}
if (document.getElementById("rr2").innerHTML=="O" && document.getElementById("rr3").innerHTML=="O" && document.getElementById("rr1").innerHTML=="O" ){document.getElementById("p").innerHTML=y+" win!";i.value=12;myVm()}

if (document.getElementById("r3").innerHTML=="X" && document.getElementById("rr3").innerHTML=="X" && document.getElementById("rrr3").innerHTML=="X" ){document.getElementById("p").innerHTML=u+" win!";i.value=12;myLl()}
if (document.getElementById("rr2").innerHTML=="X" && document.getElementById("rr3").innerHTML=="X" && document.getElementById("rr1").innerHTML=="X" ){document.getElementById("p").innerHTML=u+" win!";i.value=12;myVm();}
}
function myRRR1(){
var r=document.getElementById("rrr1").innerHTML;var x=document.getElementById("i").value;var y=document.getElementById("y").value;var u=document.getElementById("u").value;
if (r=="" && i.value<=10)
{
if (x=="1"){document.getElementById("rrr1").style.fontSize="45px";document.getElementById("rrr1").innerHTML="O";i.value=2;document.getElementById("p").innerHTML="turn : "+u;}
 if (x=="2"){document.getElementById("rrr1").style.fontSize="45px";document.getElementById("rrr1").innerHTML="X";i.value=3;document.getElementById("p").innerHTML="turn : "+y;}
  else if (x=="3"){document.getElementById("rrr1").style.fontSize="45px";document.getElementById("rrr1").innerHTML="O";i.value=4;document.getElementById("p").innerHTML="turn : "+u;}
   else if (x=="4"){document.getElementById("rrr1").style.fontSize="45px";document.getElementById("rrr1").innerHTML="X";i.value=5;document.getElementById("p").innerHTML="turn : "+y;}
    else if (x=="5"){document.getElementById("rrr1").style.fontSize="45px";document.getElementById("rrr1").innerHTML="O";i.value=6;document.getElementById("p").innerHTML="turn : "+u;}
     else if (x=="6"){document.getElementById("rrr1").style.fontSize="45px";document.getElementById("rrr1").innerHTML="X";i.value=7;document.getElementById("p").innerHTML="turn : "+y;}
      else if (x=="7"){document.getElementById("rrr1").style.fontSize="45px";document.getElementById("rrr1").innerHTML="O";i.value=8;document.getElementById("p").innerHTML="turn : "+u;}
       else if (x=="8"){document.getElementById("rrr1").style.fontSize="45px";document.getElementById("rrr1").innerHTML="X";i.value=9;document.getElementById("p").innerHTML="turn : "+y;}
        else if (x=="9"){document.getElementById("rrr1").style.fontSize="45px";document.getElementById("rrr1").innerHTML="O";i.value=10;document.getElementById("p").innerHTML="DRAW!";}
        else if (x=="10"){document.getElementById("rrr1").style.fontSize="45px";document.getElementById("rrr1").innerHTML="X";}}
 if (document.getElementById("r1").innerHTML=="O" && document.getElementById("rr1").innerHTML=="O" && document.getElementById("rrr1").innerHTML=="O" ){document.getElementById("p").innerHTML=y+" win!";i.value=12;myLf();}		
 if (document.getElementById("rrr1").innerHTML=="O" && document.getElementById("rrr2").innerHTML=="O" && document.getElementById("rrr3").innerHTML=="O" ){document.getElementById("p").innerHTML=y+" win!";i.value=12;myVl();}
 if (document.getElementById("rrr1").innerHTML=="O" && document.getElementById("rr2").innerHTML=="O" && document.getElementById("r3").innerHTML=="O" ){document.getElementById("p").innerHTML=y+" win!";i.value=12;myDl();}

 if (document.getElementById("r1").innerHTML=="X" && document.getElementById("rr1").innerHTML=="X" && document.getElementById("rrr1").innerHTML=="X" ){document.getElementById("p").innerHTML=u+" win!";i.value=12;myLf()}		
 if (document.getElementById("rrr1").innerHTML=="X" && document.getElementById("rrr2").innerHTML=="X" && document.getElementById("rrr3").innerHTML=="X" ){document.getElementById("p").innerHTML=u+" win!";i.value=12;myVl();}
 if (document.getElementById("rrr1").innerHTML=="X" && document.getElementById("rr2").innerHTML=="X" && document.getElementById("r3").innerHTML=="X" ){document.getElementById("p").innerHTML=u+" win!";i.value=12;myDl();}
 }
function myRRR2(){
var r=document.getElementById("rrr2").innerHTML;var x=document.getElementById("i").value;var y=document.getElementById("y").value;var u=document.getElementById("u").value;
if (r=="" && i.value<=10)
{
if (x=="1"){document.getElementById("rrr2").style.fontSize="45px";document.getElementById("rrr2").innerHTML="O";i.value=2;document.getElementById("p").innerHTML="turn : "+u;}
 if (x=="2"){document.getElementById("rrr2").style.fontSize="45px";document.getElementById("rrr2").innerHTML="X";i.value=3;document.getElementById("p").innerHTML="turn : "+y;}
  else if (x=="3"){document.getElementById("rrr2").style.fontSize="45px";document.getElementById("rrr2").innerHTML="O";i.value=4;document.getElementById("p").innerHTML="turn : "+u;}
   else if (x=="4"){document.getElementById("rrr2").style.fontSize="45px";document.getElementById("rrr2").innerHTML="X";i.value=5;document.getElementById("p").innerHTML="turn : "+y;}
    else if (x=="5"){document.getElementById("rrr2").style.fontSize="45px";document.getElementById("rrr2").innerHTML="O";i.value=6;document.getElementById("p").innerHTML="turn : "+u;}
     else if (x=="6"){document.getElementById("rrr2").style.fontSize="45px";document.getElementById("rrr2").innerHTML="X";i.value=7;document.getElementById("p").innerHTML="turn : "+y;}
      else if (x=="7"){document.getElementById("rrr2").style.fontSize="45px";document.getElementById("rrr2").innerHTML="O";i.value=8;document.getElementById("p").innerHTML="turn : "+u;}
       else if (x=="8"){document.getElementById("rrr2").style.fontSize="45px";document.getElementById("rrr2").innerHTML="X";i.value=9;document.getElementById("p").innerHTML="turn : "+y;}
        else if (x=="9"){document.getElementById("rrr2").style.fontSize="45px";document.getElementById("rrr2").innerHTML="O";i.value=10;document.getElementById("p").innerHTML="DRAW!";}
        else if (x=="10"){document.getElementById("rrr2").style.fontSize="45px";document.getElementById("rrr2").innerHTML="X";document.getElementById("x").style.color="red";}}
if (document.getElementById("rrr1").innerHTML=="O" && document.getElementById("rrr2").innerHTML=="O" && document.getElementById("rrr3").innerHTML=="O" ){document.getElementById("p").innerHTML=y+" win!";i.value=12;myVl();}
if (document.getElementById("r2").innerHTML=="O" && document.getElementById("rr2").innerHTML=="O" && document.getElementById("rrr2").innerHTML=="O" ){document.getElementById("p").innerHTML=y+" win!";i.value=12;myLm();}

if (document.getElementById("rrr1").innerHTML=="X" && document.getElementById("rrr2").innerHTML=="X" && document.getElementById("rrr3").innerHTML=="X" ){document.getElementById("p").innerHTML=u+" win!";i.value=12;myVl();}
if (document.getElementById("r2").innerHTML=="X" && document.getElementById("rr2").innerHTML=="X" && document.getElementById("rrr2").innerHTML=="X" ){document.getElementById("p").innerHTML=u+" win!";i.value=12;myLm();}
}
function myRRR3(){
var r=document.getElementById("rrr3").innerHTML;var x=document.getElementById("i").value;var y=document.getElementById("y").value;var u=document.getElementById("u").value;
if (r=="" && i.value<=10)
{
if (x=="1"){document.getElementById("rrr3").style.fontSize="45px";document.getElementById("rrr3").innerHTML="O";i.value=2;document.getElementById("p").innerHTML="turn : "+u;}
 if (x=="2"){document.getElementById("rrr3").style.fontSize="45px";document.getElementById("rrr3").innerHTML="X";i.value=3;document.getElementById("p").innerHTML="turn : "+y;}
  else if (x=="3"){document.getElementById("rrr3").style.fontSize="45px";document.getElementById("rrr3").innerHTML="O";i.value=4;document.getElementById("p").innerHTML="turn : "+u;}
   else if (x=="4"){document.getElementById("rrr3").style.fontSize="45px";document.getElementById("rrr3").innerHTML="X";i.value=5;document.getElementById("p").innerHTML="turn : "+y;}
    else if (x=="5"){document.getElementById("rrr3").style.fontSize="45px";document.getElementById("rrr3").innerHTML="O";i.value=6;document.getElementById("p").innerHTML="turn : "+u;}
     else if (x=="6"){document.getElementById("rrr3").style.fontSize="45px";document.getElementById("rrr3").innerHTML="X";i.value=7;document.getElementById("p").innerHTML="turn : "+y;}
      else if (x=="7"){document.getElementById("rrr3").style.fontSize="45px";document.getElementById("rrr3").innerHTML="O";i.value=8;document.getElementById("p").innerHTML="turn : "+u;}
       else if (x=="8"){document.getElementById("rrr3").style.fontSize="45px";document.getElementById("rrr3").innerHTML="X";i.value=9;document.getElementById("p").innerHTML="turn : "+y;}
        else if (x=="9"){document.getElementById("rrr3").style.fontSize="45px";document.getElementById("rrr3").innerHTML="O";i.value=10;document.getElementById("p").innerHTML="DRAW!";}
        else if (x=="10"){document.getElementById("rrr3").style.fontSize="45px";document.getElementById("rrr3").innerHTML="X";}}
if (document.getElementById("rrr1").innerHTML=="O" && document.getElementById("rrr2").innerHTML=="O" && document.getElementById("rrr3").innerHTML=="O" ){document.getElementById("p").innerHTML=y+" win!";i.value=12;myVl();}
if (document.getElementById("r3").innerHTML=="O" && document.getElementById("rr3").innerHTML=="O" && document.getElementById("rrr3").innerHTML=="O" ){document.getElementById("p").innerHTML=y+" win!";i.value=12;myLl()}
if (document.getElementById("r1").innerHTML=="O" && document.getElementById("rr2").innerHTML=="O" && document.getElementById("rrr3").innerHTML=="O" ){document.getElementById("p").innerHTML=y+" win!";i.value=12;myDf();}


if (document.getElementById("rrr1").innerHTML=="X" && document.getElementById("rrr2").innerHTML=="X" && document.getElementById("rrr3").innerHTML=="X" ){document.getElementById("p").innerHTML=u+" win!";i.value=12;myVl();}
if (document.getElementById("r3").innerHTML=="X" && document.getElementById("rr3").innerHTML=="X" && document.getElementById("rrr3").innerHTML=="X" ){document.getElementById("p").innerHTML=u+" win!";i.value=12;myLl()}
if (document.getElementById("r1").innerHTML=="X" && document.getElementById("rr2").innerHTML=="X" && document.getElementById("rrr3").innerHTML=="X" ){document.getElementById("p").innerHTML=u+" win!";i.value=12;myDf();}
}
function myR(){var y=document.getElementById("y").value;
myHd();document.getElementById("l").style.visibility="hidden";
document.getElementById("r1").innerHTML="";
document.getElementById("r2").innerHTML="";
document.getElementById("r3").innerHTML="";
document.getElementById("rr1").innerHTML="";
document.getElementById("rr2").innerHTML="";
document.getElementById("rr3").innerHTML="";
document.getElementById("rrr1").innerHTML="";
document.getElementById("rrr2").innerHTML="";
document.getElementById("rrr3").innerHTML="";
document.getElementById("p").innerHTML="turn : "+y;i.value=1; 
document.getElementById("da").style.display="none";
document.getElementById("dl").style.display="none";
document.getElementById("wl").style.display="none";
}
function myS(){var y=document.getElementById("y").value;
myHd();document.getElementById("l").style.visibility="hidden";
document.getElementById("d").style.visibility="hidden";
document.getElementById("p").style.visibility="hidden";
document.getElementById("bg").style.visibility="hidden";
document.getElementById("ox").style.visibility="hidden";document.getElementById("bt").style.visibility="hidden";
document.getElementById("loginform").style.visibility="visible";document.getElementById("r1").innerHTML="";document.getElementById("r2").innerHTML="";document.getElementById("r3").innerHTML="";
document.getElementById("rr1").innerHTML="";document.getElementById("rr2").innerHTML="";document.getElementById("rr3").innerHTML="";
document.getElementById("rrr1").innerHTML="";document.getElementById("rrr2").innerHTML="";document.getElementById("rrr3").innerHTML="";
document.getElementById("p").innerHTML="turn : "+y;i.value=1;document.getElementById("c8").style.visibility="hidden";
document.getElementById("dbva").style.visibility="hidden";document.getElementById("da").style.display="none";
document.getElementById("dl").style.display="none";
document.getElementById("wl").style.display="none";
document.getElementById("da").style.display="none";document.getElementById("b").style.visibility="hidden";document.getElementById("c").style.visibility="hidden";
}
function starT(){
var y=document.getElementById("y").value;
var u=document.getElementById("u").value;
if (u==""){alert('please fill');}
else if (y==""){alert('please fill');}
else if (y==u){alert('please write the opponent and yours name');}
else {document.getElementById("x").innerHTML=u+" [X] ";document.getElementById("p").innerHTML="turn : "+y;
var x=document.getElementById("i").value;i.value=1;
document.getElementById("ox").style.visibility="visible";document.getElementById("bg").style.visibility="visible";
document.getElementById("p").style.visibility="visible";document.getElementById("bt").style.visibility="visible";
document.getElementById("loginform").style.visibility = "hidden";document.getElementById("o").innerHTML =y+"[O]";
}}
function myDf(){document.getElementById("l").style.visibility="visible";document.getElementById("l").style.animation="df 1s ";
document.getElementById("l").style.animationFillMode="forwards";
}
function myDl(){document.getElementById("l").style.visibility="visible";document.getElementById("l").style.animation="dl 1s ";
document.getElementById("l").style.animationFillMode="forwards";
}
function myDda(){document.getElementById("da").style.display="block";}
function myDdl(){document.getElementById("dl").style.display="block";}
function myDwl(){document.getElementById("wl").style.display="block";}
function myLm(){document.getElementById("l").style.visibility="visible";document.getElementById("l").style.animation="hm 1s ";
document.getElementById("l").style.animationFillMode="forwards";}
function myLf(){document.getElementById("l").style.visibility="visible";document.getElementById("l").style.animation="hf 1s ";
document.getElementById("l").style.animationFillMode="forwards";}
function myLl(){document.getElementById("l").style.visibility="visible";document.getElementById("l").style.animation="hl 1s ";
document.getElementById("l").style.animationFillMode="forwards";}
function myVm(){document.getElementById("l").style.visibility="visible";document.getElementById("l").style.animation="vm 1s ";
document.getElementById("l").style.animationFillMode="forwards";}
function myVf(){document.getElementById("l").style.visibility="visible";document.getElementById("l").style.animation="vf 1s ";
document.getElementById("l").style.animationFillMode="forwards";}
function myVl(){document.getElementById("l").style.visibility="visible";document.getElementById("l").style.animation="vl 1s ";
document.getElementById("l").style.animationFillMode="forwards";}
function myHd(){document.getElementById("l").style.animation="myhd 1s ";
document.getElementById("l").style.animationFillMode="forwards";}
function myAI(){
document.getElementById("l")
}
</script>
</body>
</html>