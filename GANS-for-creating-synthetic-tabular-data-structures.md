This page is associated with the "Use of generative adversarial networks to create synthetic data" abstract submitted/accepted at Society of Epidemiologic Research 2024 Annual Conference.

**Diagram of a conditional tabular generative adversarial network:**

![image](https://github.com/Hayden-L-Smith/GANS-creating-synthetic-data-/assets/32366642/6ceb4f87-fdf4-44d2-8670-798221f1eeb0)


***




# **Two examples were presented:**

**-Simple bivariate (simulated: panel below fit with RGAN package in R)**
![image](https://github.com/Hayden-L-Smith/GANS-creating-synthetic-data-/assets/32366642/1ecd2936-2bf5-421c-a279-ce1b6b42104d)







**-Multivariate (selective version of Framingham Study: panel below fit with CTGAN package in Python)**


![image](https://github.com/Hayden-L-Smith/GANS-creating-synthetic-data-/assets/32366642/f164ea4a-190a-4804-8dcd-b690b31a3eaa)

_**Fit/Convergence:**_

![image](https://github.com/Hayden-L-Smith/GANS-creating-synthetic-data-/assets/32366642/9b429c40-783e-4dd9-9cbd-60079de6d80b)

_**Machine Learning Efficacy:**_

<html xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=PowerPoint.Slide>
<meta name=Generator content="Microsoft PowerPoint 15">
<style>
<!--tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
td
	{padding-top:1.0px;
	padding-right:1.0px;
	padding-left:1.0px;
	mso-ignore:padding;
	color:windowtext;
	font-size:18.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;}
.oa1
	{border:1.0pt solid black;
	vertical-align:top;
	padding-bottom:3.6pt;
	padding-left:7.2pt;
	padding-top:3.6pt;
	padding-right:7.2pt;}
.oa2
	{border:1.0pt solid;
	vertical-align:top;
	padding-bottom:3.6pt;
	padding-left:7.2pt;
	padding-top:3.6pt;
	padding-right:7.2pt;}
.oa3
	{vertical-align:top;
	padding-bottom:3.6pt;
	padding-left:7.2pt;
	padding-top:3.6pt;
	padding-right:7.2pt;}
.oa4
	{border:1.0pt solid black;
	background:#E7E7E7;
	mso-pattern:auto none;
	vertical-align:top;
	padding-bottom:3.6pt;
	padding-left:7.2pt;
	padding-top:3.6pt;
	padding-right:7.2pt;}
.oa5
	{border:1.0pt solid black;
	background:#E7E7E7;
	mso-pattern:auto none;
	text-align:center;
	vertical-align:top;
	padding-bottom:3.6pt;
	padding-left:7.2pt;
	padding-top:3.6pt;
	padding-right:7.2pt;}
.oa6
	{border:1.0pt solid black;
	text-align:center;
	vertical-align:top;
	padding-bottom:3.6pt;
	padding-left:7.2pt;
	padding-top:3.6pt;
	padding-right:7.2pt;}
-->
</style>
</head>

<body>
<!--StartFragment-->


Machine   learning efficacy: Models fit using fake data with real and fake datasets   scored.                                                       Reporting F1-score or RMSE for cat. or cont. variables, respectively)
--
Model                                                                    | Status | Sex | Smoking   Status | Age | Diastolic   BP | Systolic   BP
Decision   Tree         (real)                                    (fake) | 0.580   0.613 | 0.578   0.633 | 0.300   0.355 | 0.034   0.040 | 0.032   0.043 | 0.018   0.025
Regression              (real)                                    (fake) | 0.610   0.632 | 0.538   0.610 | 0.404   0.473 | 0.050   0.042 | 0.065   0.072 | 0.015   0.029
Random   Forest      (real)                                    (fake) | 0.613   0.677 | 0.620   0.690 | 0.344   0.418 | 0.050   0.050 | 0.028   0.045 | 0.016   0.016



<!--EndFragment-->
</body>

</html>

