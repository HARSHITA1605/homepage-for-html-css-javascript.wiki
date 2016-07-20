Welcome to the homepage-for-html-css-javascript wiki!
<!DOCTYPE html>
<html>
<head>
<title>HOMEPAGE </title>
<link rel="Stylesheet" href="mystyle.css"></link>
<style>
body
	{
	background-image:url("G:/Harshitacsb6/homepage/web.jpg");
	background-repeat:no-repeat;
	background-size:100%;
	}
#id1{
height:300px;
width:420px;
margin-top:500px;
}

</style>
<body >
<img src="G:/Harshitacsb6/homepage/web.jpg" width=1350px>
<!--<div class="dropdown">
<button onclick="myFunction()" class="dropbtn">HTML</button>
  <div id="myDropdown" class="dropdown-content">
    <a href="#info">INRTODUCTION</a>
    <a href="htmlquestions.html">HTML 5 PROGRAMS</a>
  </div>
<button onclick="myFunction()" class="dropbtn">CSS</button>
  <div id="myDropdown" class="dropdown-content">
    <a href="#dom">INTRODUCTION</a>
    <a href="cssquestions.html">CSS 3 PROGRAMS</a>
  </div>
<button onclick="myFunction()" class="dropbtn">JAVA SCRIPT</button>
  <div id="myDropdown" class="dropdown-content">
    <a href="#info">INTRODUCTION</a>
    <a href="javascriptquestions.html">JS SCRIPT PROGRAMS</a>
  </div>
<button onclick="myFunction()" class="dropbtn">PHP</button>
  <div id="myDropdown" class="dropdown-content">
    <a href="#info">INTRODUCTION/a>
    <a href="#contact">PHP PROGRAMS</a>
  </div>

</div>
-->
<div><nav id="menus"  align="left">
 <div class="dropdown">
  <button class="dropbtn">HTML</button>
<div class="dropdown-content">
    <a href="#">INTRODUCTION</a>
    <a href="htmlquestions.html">HTML 5 PROGRAMS</a>
  </div>
</div><div class="dropdown">
  <button class="dropbtn">CSS</button>
  <div class="dropdown-content">
    <a href="#">INTRODUCTION</a>
    <a href="cssquestions.html">CSS3 PROGRAMS</a>
  </div>
</div><div class="dropdown">
  <button class="dropbtn">JAVA SCRIPT</button>
  <div class="dropdown-content">
    <a href="#">INTRODUCTION</a>
    <a href="javascriptquestions.html">JS PROGRAMS</a>
  </div>
</div><div class="dropdown">
  <button class="dropbtn">PHP</button>
  <div class="dropdown-content">
    <a href="#">INTRODUCTION </a>
    <a href="#">PHP PROGRAMS</a>
      </div>
</div>
</div></nav></div>
<script>
/* When the user clicks on the button, 
toggle between hiding and showing the dropdown content */
function myFunction() {
    document.getElementById("myDropdown").classList.toggle("show");
}

// Close the dropdown if the user clicks outside of it
window.onclick = function(event) {
  if (!event.target.matches('.dropbtn')) {

    var dropdowns = document.getElementsByClassName("dropdown-content");
    var i;
    for (i = 0; i < dropdowns.length; i++) {
      var openDropdown = dropdowns[i];
      if (openDropdown.classList.contains('show')) {
        openDropdown.classList.remove('show');
      }
    }
  }
}
</script>
<a href="htmlinterface.html"><img id="id1" src="G:/Harshitacsb6/homepage/html.jpg"></a>
<a href="cssinterface.html"><img id="id1" src="G:/Harshitacsb6/homepage/css.png"></a>
<a href="javainterface.html"><img id="id1" src="G:/Harshitacsb6/homepage/javascript.png"></a>
</body>
</html>




