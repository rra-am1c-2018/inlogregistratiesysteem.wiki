Welcome to the inlogregistratiesysteem wiki!
Dit is wat code die ik schrijf
`<script></script>`


`<?php
session_start();
if (isset($_POST["avatarNamePost"])) {
//Variables for the connection
	include("./connect_db.php");
	
//Variable from the user	
	$avatarName = $_POST["avatarNamePost"];
	$age = $_POST["agePost"];
	$score = $_POST["score"];
	$userID = $_SESSION["id"];`
