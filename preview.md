---
title: Surefire Report
---


<script>
function toggleDisplay(elementId) {
 var elm = document.getElementById(elementId + '-error');
 if (elm == null) {
  elm = document.getElementById(elementId + '-failure');
 }
 if (elm && typeof elm.style != "undefined") {
  if (elm.style.display == "none") {
   elm.style.display = "";
   document.getElementById(elementId + '-off').style.display = "none";
   document.getElementById(elementId + '-on').style.display = "inline";
  } else if (elm.style.display == "") {   elm.style.display = "none";
   document.getElementById(elementId + '-off').style.display = "inline";
   document.getElementById(elementId + '-on').style.display = "none";
  }
 }
 }
</script>
<a id="Surefire_Report"></a>
# Surefire Report

<a id="Summary"></a>
## Summary

\[[Summary](#Summary)\] \[[Package List](#Package_List)\] \[[Test Cases](#Test_Cases)\]

  
|Tests|Errors|Failures|Skipped|Success Rate|Time|
|---|---|---|---|---|---|
|1|0|0|0|100%|0\.058 s|
  
Note: failures are anticipated and checked for with assertions while errors are unanticipated.

  
<a id="Package_List"></a>
## Package List

\[[Summary](#Summary)\] \[[Package List](#Package_List)\] \[[Test Cases](#Test_Cases)\]

  
|Package|Tests|Errors|Failures|Skipped|Success Rate|Time|
|---|---|---|---|---|---|---|
|[com.github.perpignane.sebastien.surefirereport](#com.github.perpignane.sebastien.surefirereport)|1|0|0|0|100%|0\.058 s|
  
Note: package statistics are not computed recursively, they only sum up all of its testsuites numbers.

<a id="com.github.perpignane.sebastien.surefirereport"></a>
### com.github.perpignane.sebastien.surefirereport

|\-|Class|Tests|Errors|Failures|Skipped|Success Rate|Time|
|---|---|---|---|---|---|---|---|
|[![](images/icon_success_sml.gif)](#com.github.perpignane.sebastien.surefirereport.MainTest)|[MainTest](#com.github.perpignane.sebastien.surefirereport.MainTest)|1|0|0|0|100%|0\.058 s|
  
<a id="Test_Cases"></a>
## Test Cases

\[[Summary](#Summary)\] \[[Package List](#Package_List)\] \[[Test Cases](#Test_Cases)\]

<a id="com.github.perpignane.sebastien.surefirereport.MainTest"></a>
### MainTest

|![](images/icon_success_sml.gif)|add|0\.041 s|
|---|---|---|
  
