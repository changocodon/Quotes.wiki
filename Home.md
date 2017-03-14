Welcome to the oneuponthetime wiki!
<!DOCTYPE html>
<html>
<head>
<script>
function myFunction(i) {
    var a = document.getElementById("demo"+i).innerHTML = i;
}
</script>
</head>

<body>

<h1>JavaScript in Head</h1>

<p id="demo1">A Paragraph1.</p>
<p id="demo2">A Paragraph2.</p>
<p id="demo3">A Paragraph3.</p>

<button type="button" onclick="myFunction(1)">Try it1</button>
<button type="button" onclick="myFunction(2)">Try it2</button>
<button type="button" onclick="myFunction(3)">Try it3</button>

</body>
</html> 
