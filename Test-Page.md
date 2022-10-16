<style type="text/css">
svg.railroad-diagram {
    background-color: hsl(30,20%,95%);
}
svg.railroad-diagram path {
    stroke-width: 3;
    stroke: black;
    fill: rgba(0,0,0,0);
}
svg.railroad-diagram text {
    font: bold 14px monospace;
    text-anchor: middle;
    white-space: pre;
}
svg.railroad-diagram text.diagram-text {
    font-size: 12px;
}
svg.railroad-diagram text.diagram-arrow {
    font-size: 16px;
}
svg.railroad-diagram text.label {
    text-anchor: start;
}
svg.railroad-diagram text.comment {
    font: italic 12px monospace;
}
svg.railroad-diagram g.non-terminal text {
    /*font-style: italic;*/
}
svg.railroad-diagram rect {
    stroke-width: 3;
    stroke: black;
    fill: hsl(120,100%,90%);
}
svg.railroad-diagram rect.group-box {
    stroke: gray;
    stroke-dasharray: 10 5;
    fill: none;
}
svg.railroad-diagram path.diagram-text {
    stroke-width: 3;
    stroke: black;
    fill: white;
    cursor: help;
}
svg.railroad-diagram g.diagram-text:hover path.diagram-text {
    fill: #eee;
}
</style>
</head>

<body>
<h1>Pop-11 Grammar</h1>

<div><svg class="railroad-diagram" height="62" viewBox="0 0 284.0 62" width="284.0" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
<g transform="translate(.5 .5)">
<style>/* <![CDATA[ */
	svg.railroad-diagram {
		background-color:hsl(30,20%,95%);
	}
	svg.railroad-diagram path {
		stroke-width:3;
		stroke:black;
		fill:rgba(0,0,0,0);
	}
	svg.railroad-diagram text {
		font:bold 14px monospace;
		text-anchor:middle;
	}
	svg.railroad-diagram text.label{
		text-anchor:start;
	}
	svg.railroad-diagram text.comment{
		font:italic 12px monospace;
	}
	svg.railroad-diagram rect{
		stroke-width:3;
		stroke:black;
		fill:hsl(120,100%,90%);
	}
	svg.railroad-diagram rect.group-box {
		stroke: gray;
		stroke-dasharray: 10 5;
		fill: none;
	}

/* ]]> */
</style><g>
<path d="M20 21v20m10 -20v20m-10 -10h20"></path></g><path d="M40 31h10"></path><g class="non-terminal ">
<path d="M50 31h0.0"></path><path d="M109.0 31h0.0"></path><text class="comment" x="79.5" y="36">Grammar</text></g><path d="M109 31h10"></path><path d="M119 31h10"></path><g class="non-terminal ">
<path d="M129 31h0.0"></path><path d="M234.0 31h0.0"></path><rect height="22" width="105.0" x="129.0" y="20"></rect><text x="181.5" y="35">expression</text></g><path d="M234.0 31h10"></path><path d="M 244.0 31 h 20 m -10 -10 v 20 m 10 -20 v 20"></path></g></svg></div>
<div><svg class="railroad-diagram" height="71" viewBox="0 0 410.0 71" width="410.0" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
<g transform="translate(.5 .5)">
<style>/* <![CDATA[ */
	svg.railroad-diagram {
		background-color:hsl(30,20%,95%);
	}
	svg.railroad-diagram path {
		stroke-width:3;
		stroke:black;
		fill:rgba(0,0,0,0);
	}
	svg.railroad-diagram text {
		font:bold 14px monospace;
		text-anchor:middle;
	}
	svg.railroad-diagram text.label{
		text-anchor:start;
	}
	svg.railroad-diagram text.comment{
		font:italic 12px monospace;
	}
	svg.railroad-diagram rect{
		stroke-width:3;
		stroke:black;
		fill:hsl(120,100%,90%);
	}
	svg.railroad-diagram rect.group-box {
		stroke: gray;
		stroke-dasharray: 10 5;
		fill: none;
	}

/* ]]> */
</style><g>
<path d="M20 30v20m10 -20v20m-10 -10h20"></path></g><path d="M40 40h10"></path><g class="non-terminal ">
<path d="M50 40h0.0"></path><path d="M130.0 40h0.0"></path><text class="comment" x="90.0" y="45">Expression</text></g><path d="M130 40h10"></path><g>
<path d="M140 40h0.0"></path><path d="M370.0 40h0.0"></path><path d="M140.0 40a10 10 0 0 0 10 -10v0a10 10 0 0 1 10 -10"></path><g>
<path d="M160.0 20h190.0"></path></g><path d="M350.0 20a10 10 0 0 1 10 10v0a10 10 0 0 0 10 10"></path><path d="M140.0 40h20"></path><g class="non-terminal ">
<path d="M160.0 40h0.0"></path><path d="M350.0 40h0.0"></path><rect height="22" width="190.0" x="160.0" y="29"></rect><text x="255.0" y="44">non empty expression</text></g><path d="M350.0 40h20"></path></g><path d="M 370.0 40 h 20 m -10 -10 v 20 m 10 -20 v 20"></path></g></svg></div>
<div><svg class="railroad-diagram" height="542" viewBox="0 0 466.0 542" width="466.0" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
<g transform="translate(.5 .5)">
<style>/* <![CDATA[ */
	svg.railroad-diagram {
		background-color:hsl(30,20%,95%);
	}
	svg.railroad-diagram path {
		stroke-width:3;
		stroke:black;
		fill:rgba(0,0,0,0);
	}
	svg.railroad-diagram text {
		font:bold 14px monospace;
		text-anchor:middle;
	}
	svg.railroad-diagram text.label{
		text-anchor:start;
	}
	svg.railroad-diagram text.comment{
		font:italic 12px monospace;
	}
	svg.railroad-diagram rect{
		stroke-width:3;
		stroke:black;
		fill:hsl(120,100%,90%);
	}
	svg.railroad-diagram rect.group-box {
		stroke: gray;
		stroke-dasharray: 10 5;
		fill: none;
	}

/* ]]> */
</style><g>
<path d="M20 21v20m10 -20v20m-10 -10h20"></path></g><path d="M40 31h10"></path><g class="non-terminal ">
<path d="M50 31h0.0"></path><path d="M186.0 31h0.0"></path><text class="comment" x="118.0" y="36">NonEmptyExpression</text></g><path d="M186 31h10"></path><g>
<path d="M196 31h0.0"></path><path d="M426.0 31h0.0"></path><path d="M196.0 31h20"></path><g class="non-terminal ">
<path d="M216.0 31h55.25"></path><path d="M350.75 31h55.25"></path><rect height="22" width="79.5" x="271.25" y="20"></rect><text x="311.0" y="35">literal</text></g><path d="M406.0 31h20"></path><path d="M196.0 31a10 10 0 0 1 10 10v10a10 10 0 0 0 10 10"></path><g class="non-terminal ">
<path d="M216.0 61h4.25"></path><path d="M401.75 61h4.25"></path><rect height="22" width="181.5" x="220.25" y="50"></rect><text x="311.0" y="65">constant expression</text></g><path d="M406.0 61a10 10 0 0 0 10 -10v-10a10 10 0 0 1 10 -10"></path><path d="M196.0 31a10 10 0 0 1 10 10v40a10 10 0 0 0 10 10"></path><g class="non-terminal ">
<path d="M216.0 91h51.0"></path><path d="M355.0 91h51.0"></path><rect height="22" width="88.0" x="267.0" y="80"></rect><text x="311.0" y="95">variable</text></g><path d="M406.0 91a10 10 0 0 0 10 -10v-40a10 10 0 0 1 10 -10"></path><path d="M196.0 31a10 10 0 0 1 10 10v70a10 10 0 0 0 10 10"></path><g class="non-terminal ">
<path d="M216.0 121h42.5"></path><path d="M363.5 121h42.5"></path><rect height="22" width="105.0" x="258.5" y="110"></rect><text x="311.0" y="125">assignment</text></g><path d="M406.0 121a10 10 0 0 0 10 -10v-70a10 10 0 0 1 10 -10"></path><path d="M196.0 31a10 10 0 0 1 10 10v100a10 10 0 0 0 10 10"></path><g class="non-terminal ">
<path d="M216.0 151h42.5"></path><path d="M363.5 151h42.5"></path><rect height="22" width="105.0" x="258.5" y="140"></rect><text x="311.0" y="155">definition</text></g><path d="M406.0 151a10 10 0 0 0 10 -10v-100a10 10 0 0 1 10 -10"></path><path d="M196.0 31a10 10 0 0 1 10 10v130a10 10 0 0 0 10 10"></path><g class="non-terminal ">
<path d="M216.0 181h38.25"></path><path d="M367.75 181h38.25"></path><rect height="22" width="113.5" x="254.25" y="170"></rect><text x="311.0" y="185">declaration</text></g><path d="M406.0 181a10 10 0 0 0 10 -10v-130a10 10 0 0 1 10 -10"></path><path d="M196.0 31a10 10 0 0 1 10 10v160a10 10 0 0 0 10 10"></path><g class="non-terminal ">
<path d="M216.0 211h38.25"></path><path d="M367.75 211h38.25"></path><rect height="22" width="113.5" x="254.25" y="200"></rect><text x="311.0" y="215">conditional</text></g><path d="M406.0 211a10 10 0 0 0 10 -10v-160a10 10 0 0 1 10 -10"></path><path d="M196.0 31a10 10 0 0 1 10 10v190a10 10 0 0 0 10 10"></path><g class="non-terminal ">
<path d="M216.0 241h8.5"></path><path d="M397.5 241h8.5"></path><rect height="22" width="173.0" x="224.5" y="230"></rect><text x="311.0" y="245">boolean expression</text></g><path d="M406.0 241a10 10 0 0 0 10 -10v-190a10 10 0 0 1 10 -10"></path><path d="M196.0 31a10 10 0 0 1 10 10v220a10 10 0 0 0 10 10"></path><g class="non-terminal ">
<path d="M216.0 271h46.75"></path><path d="M359.25 271h46.75"></path><rect height="22" width="96.5" x="262.75" y="260"></rect><text x="311.0" y="275">iterative</text></g><path d="M406.0 271a10 10 0 0 0 10 -10v-220a10 10 0 0 1 10 -10"></path><path d="M196.0 31a10 10 0 0 1 10 10v250a10 10 0 0 0 10 10"></path><g class="non-terminal ">
<path d="M216.0 301h4.25"></path><path d="M401.75 301h4.25"></path><rect height="22" width="181.5" x="220.25" y="290"></rect><text x="311.0" y="305">operator expression</text></g><path d="M406.0 301a10 10 0 0 0 10 -10v-250a10 10 0 0 1 10 -10"></path><path d="M196.0 31a10 10 0 0 1 10 10v280a10 10 0 0 0 10 10"></path><g class="non-terminal ">
<path d="M216.0 331h0.0"></path><path d="M406.0 331h0.0"></path><rect height="22" width="190.0" x="216.0" y="320"></rect><text x="311.0" y="335">function application</text></g><path d="M406.0 331a10 10 0 0 0 10 -10v-280a10 10 0 0 1 10 -10"></path><path d="M196.0 31a10 10 0 0 1 10 10v310a10 10 0 0 0 10 10"></path><g class="non-terminal ">
<path d="M216.0 361h68.0"></path><path d="M338.0 361h68.0"></path><rect height="22" width="54.0" x="284.0" y="350"></rect><text x="311.0" y="365">jump</text></g><path d="M406.0 361a10 10 0 0 0 10 -10v-310a10 10 0 0 1 10 -10"></path><path d="M196.0 31a10 10 0 0 1 10 10v340a10 10 0 0 0 10 10"></path><g class="non-terminal ">
<path d="M216.0 391h63.75"></path><path d="M342.25 391h63.75"></path><rect height="22" width="62.5" x="279.75" y="380"></rect><text x="311.0" y="395">label</text></g><path d="M406.0 391a10 10 0 0 0 10 -10v-340a10 10 0 0 1 10 -10"></path><path d="M196.0 31a10 10 0 0 1 10 10v370a10 10 0 0 0 10 10"></path><g class="non-terminal ">
<path d="M216.0 421h42.5"></path><path d="M363.5 421h42.5"></path><rect height="22" width="105.0" x="258.5" y="410"></rect><text x="311.0" y="425">loop exits</text></g><path d="M406.0 421a10 10 0 0 0 10 -10v-370a10 10 0 0 1 10 -10"></path><path d="M196.0 31a10 10 0 0 1 10 10v400a10 10 0 0 0 10 10"></path><g class="non-terminal ">
<path d="M216.0 451h12.75"></path><path d="M393.25 451h12.75"></path><rect height="22" width="164.5" x="228.75" y="440"></rect><text x="311.0" y="455">return expression</text></g><path d="M406.0 451a10 10 0 0 0 10 -10v-400a10 10 0 0 1 10 -10"></path><path d="M196.0 31a10 10 0 0 1 10 10v430a10 10 0 0 0 10 10"></path><g>
<path d="M216.0 481h2.5"></path><path d="M403.5 481h2.5"></path><g class="terminal ">
<path d="M218.5 481h0.0"></path><path d="M247.0 481h0.0"></path><rect height="22" rx="10" ry="10" width="28.5" x="218.5" y="470"></rect><text x="232.75" y="485">(</text></g><path d="M247.0 481h10"></path><path d="M257.0 481h10"></path><g class="non-terminal ">
<path d="M267.0 481h0.0"></path><path d="M355.0 481h0.0"></path><rect height="22" width="88.0" x="267.0" y="470"></rect><text x="311.0" y="485">sequence</text></g><path d="M355.0 481h10"></path><path d="M365.0 481h10"></path><g class="terminal ">
<path d="M375.0 481h0.0"></path><path d="M403.5 481h0.0"></path><rect height="22" rx="10" ry="10" width="28.5" x="375.0" y="470"></rect><text x="389.25" y="485">)</text></g></g><path d="M406.0 481a10 10 0 0 0 10 -10v-430a10 10 0 0 1 10 -10"></path><path d="M196.0 31a10 10 0 0 1 10 10v460a10 10 0 0 0 10 10"></path><g class="non-terminal ">
<path d="M216.0 511h63.75"></path><path d="M342.25 511h63.75"></path><rect height="22" width="62.5" x="279.75" y="500"></rect><text x="311.0" y="515">block</text></g><path d="M406.0 511a10 10 0 0 0 10 -10v-460a10 10 0 0 1 10 -10"></path></g><path d="M 426.0 31 h 20 m -10 -10 v 20 m 10 -20 v 20"></path></g></svg></div>
<div><svg class="railroad-diagram" height="122" viewBox="0 0 451.0 122" width="451.0" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
<g transform="translate(.5 .5)">
<style>/* <![CDATA[ */
	svg.railroad-diagram {
		background-color:hsl(30,20%,95%);
	}
	svg.railroad-diagram path {
		stroke-width:3;
		stroke:black;
		fill:rgba(0,0,0,0);
	}
	svg.railroad-diagram text {
		font:bold 14px monospace;
		text-anchor:middle;
	}
	svg.railroad-diagram text.label{
		text-anchor:start;
	}
	svg.railroad-diagram text.comment{
		font:italic 12px monospace;
	}
	svg.railroad-diagram rect{
		stroke-width:3;
		stroke:black;
		fill:hsl(120,100%,90%);
	}
	svg.railroad-diagram rect.group-box {
		stroke: gray;
		stroke-dasharray: 10 5;
		fill: none;
	}

/* ]]> */
</style><g>
<path d="M20 21v20m10 -20v20m-10 -10h20"></path></g><path d="M40 31h10"></path><g class="non-terminal ">
<path d="M50 31h0.0"></path><path d="M193.0 31h0.0"></path><text class="comment" x="121.5" y="36">Constant expression</text></g><path d="M193 31h10"></path><g>
<path d="M203 31h0.0"></path><path d="M411.0 31h0.0"></path><path d="M203.0 31h20"></path><g class="non-terminal ">
<path d="M223.0 31h35.75"></path><path d="M355.25 31h35.75"></path><rect height="22" width="96.5" x="258.75" y="20"></rect><text x="307.0" y="35">construct</text></g><path d="M391.0 31h20"></path><path d="M203.0 31a10 10 0 0 1 10 10v10a10 10 0 0 0 10 10"></path><g>
<path d="M223.0 61h8.5"></path><path d="M382.5 61h8.5"></path><g class="terminal ">
<path d="M231.5 61h0.0"></path><path d="M260.0 61h0.0"></path><rect height="22" rx="10" ry="10" width="28.5" x="231.5" y="50"></rect><text x="245.75" y="65">"</text></g><path d="M260.0 61h10"></path><path d="M270.0 61h10"></path><g class="non-terminal ">
<path d="M280.0 61h0.0"></path><path d="M334.0 61h0.0"></path><rect height="22" width="54.0" x="280.0" y="50"></rect><text x="307.0" y="65">word</text></g><path d="M334.0 61h10"></path><path d="M344.0 61h10"></path><g class="terminal ">
<path d="M354.0 61h0.0"></path><path d="M382.5 61h0.0"></path><rect height="22" rx="10" ry="10" width="28.5" x="354.0" y="50"></rect><text x="368.25" y="65">"</text></g></g><path d="M391.0 61a10 10 0 0 0 10 -10v-10a10 10 0 0 1 10 -10"></path><path d="M203.0 31a10 10 0 0 1 10 10v40a10 10 0 0 0 10 10"></path><g>
<path d="M223.0 91h0.0"></path><path d="M391.0 91h0.0"></path><g class="terminal ">
<path d="M223.0 91h0.0"></path><path d="M251.5 91h0.0"></path><rect height="22" rx="10" ry="10" width="28.5" x="223.0" y="80"></rect><text x="237.25" y="95">"</text></g><path d="M251.5 91h10"></path><path d="M261.5 91h10"></path><g class="non-terminal ">
<path d="M271.5 91h0.0"></path><path d="M342.5 91h0.0"></path><rect height="22" width="71.0" x="271.5" y="80"></rect><text x="307.0" y="95">string</text></g><path d="M342.5 91h10"></path><path d="M352.5 91h10"></path><g class="terminal ">
<path d="M362.5 91h0.0"></path><path d="M391.0 91h0.0"></path><rect height="22" rx="10" ry="10" width="28.5" x="362.5" y="80"></rect><text x="376.75" y="95">"</text></g></g><path d="M391.0 91a10 10 0 0 0 10 -10v-40a10 10 0 0 1 10 -10"></path></g><path d="M 411.0 31 h 20 m -10 -10 v 20 m 10 -20 v 20"></path></g></svg></div>
<div><svg class="railroad-diagram" height="120" viewBox="0 0 1068.0 120" width="1068.0" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
<g transform="translate(.5 .5)">
<style>/* <![CDATA[ */
	svg.railroad-diagram {
		background-color:hsl(30,20%,95%);
	}
	svg.railroad-diagram path {
		stroke-width:3;
		stroke:black;
		fill:rgba(0,0,0,0);
	}
	svg.railroad-diagram text {
		font:bold 14px monospace;
		text-anchor:middle;
	}
	svg.railroad-diagram text.label{
		text-anchor:start;
	}
	svg.railroad-diagram text.comment{
		font:italic 12px monospace;
	}
	svg.railroad-diagram rect{
		stroke-width:3;
		stroke:black;
		fill:hsl(120,100%,90%);
	}
	svg.railroad-diagram rect.group-box {
		stroke: gray;
		stroke-dasharray: 10 5;
		fill: none;
	}

/* ]]> */
</style><g>
<path d="M20 21v20m10 -20v20m-10 -10h20"></path></g><path d="M40 31h10"></path><g class="non-terminal ">
<path d="M50 31h0.0"></path><path d="M130.0 31h0.0"></path><text class="comment" x="90.0" y="36">Definition</text></g><path d="M130 31h10"></path><path d="M140 31h10"></path><g class="terminal ">
<path d="M150 31h0.0"></path><path d="M221.0 31h0.0"></path><rect height="22" rx="10" ry="10" width="71.0" x="150.0" y="20"></rect><text x="185.5" y="35">define</text></g><path d="M221.0 31h10"></path><path d="M231.0 31h10"></path><g class="non-terminal ">
<path d="M241.0 31h0.0"></path><path d="M295.0 31h0.0"></path><rect height="22" width="54.0" x="241.0" y="20"></rect><text x="268.0" y="35">word</text></g><path d="M295.0 31h10"></path><g>
<path d="M305.0 31h0.0"></path><path d="M550.0 31h0.0"></path><path d="M305.0 31h20"></path><g>
<path d="M325.0 31h205.0"></path></g><path d="M530.0 31h20"></path><path d="M305.0 31a10 10 0 0 1 10 10v8a10 10 0 0 0 10 10"></path><g>
<path d="M325.0 59h0.0"></path><path d="M530.0 59h0.0"></path><g class="terminal ">
<path d="M325.0 59h0.0"></path><path d="M353.5 59h0.0"></path><rect height="22" rx="10" ry="10" width="28.5" x="325.0" y="48"></rect><text x="339.25" y="63">(</text></g><path d="M353.5 59h10"></path><g>
<path d="M363.5 59h0.0"></path><path d="M491.5 59h0.0"></path><path d="M363.5 59a10 10 0 0 0 10 -10v0a10 10 0 0 1 10 -10"></path><g>
<path d="M383.5 39h88.0"></path></g><path d="M471.5 39a10 10 0 0 1 10 10v0a10 10 0 0 0 10 10"></path><path d="M363.5 59h20"></path><g class="non-terminal ">
<path d="M383.5 59h0.0"></path><path d="M471.5 59h0.0"></path><rect height="22" width="88.0" x="383.5" y="48"></rect><text x="427.5" y="63">varslist</text></g><path d="M471.5 59h20"></path></g><path d="M491.5 59h10"></path><g class="terminal ">
<path d="M501.5 59h0.0"></path><path d="M530.0 59h0.0"></path><rect height="22" rx="10" ry="10" width="28.5" x="501.5" y="48"></rect><text x="515.75" y="63">)</text></g></g><path d="M530.0 59a10 10 0 0 0 10 -10v-8a10 10 0 0 1 10 -10"></path><path d="M305.0 31a10 10 0 0 1 10 10v38a10 10 0 0 0 10 10"></path><g class="non-terminal ">
<path d="M325.0 89h58.5"></path><path d="M471.5 89h58.5"></path><rect height="22" width="88.0" x="383.5" y="78"></rect><text x="427.5" y="93">varslist</text></g><path d="M530.0 89a10 10 0 0 0 10 -10v-38a10 10 0 0 1 10 -10"></path></g><g>
<path d="M550.0 31h0.0"></path><path d="M755.0 31h0.0"></path><path d="M550.0 31h20"></path><g>
<path d="M570.0 31h165.0"></path></g><path d="M735.0 31h20"></path><path d="M550.0 31a10 10 0 0 1 10 10v0a10 10 0 0 0 10 10"></path><g>
<path d="M570.0 51h0.0"></path><path d="M735.0 51h0.0"></path><path d="M570.0 51h10"></path><g>
<path d="M580.0 51h0.0"></path><path d="M725.0 51h0.0"></path><g class="terminal ">
<path d="M580.0 51h0.0"></path><path d="M617.0 51h0.0"></path><rect height="22" rx="10" ry="10" width="37.0" x="580.0" y="40"></rect><text x="598.5" y="55">-></text></g><path d="M617.0 51h10"></path><path d="M627.0 51h10"></path><g class="non-terminal ">
<path d="M637.0 51h0.0"></path><path d="M725.0 51h0.0"></path><rect height="22" width="88.0" x="637.0" y="40"></rect><text x="681.0" y="55">varslist</text></g></g><path d="M725.0 51h10"></path><path d="M580.0 51a10 10 0 0 0 -10 10v10a10 10 0 0 0 10 10"></path><g class="terminal ">
<path d="M580.0 81h45.5"></path><path d="M679.5 81h45.5"></path><rect height="22" rx="10" ry="10" width="54.0" x="625.5" y="70"></rect><text x="652.5" y="85">None</text></g><path d="M725.0 81a10 10 0 0 0 10 -10v-10a10 10 0 0 0 -10 -10"></path></g><path d="M735.0 51a10 10 0 0 0 10 -10v0a10 10 0 0 1 10 -10"></path></g><path d="M755.0 31h10"></path><g class="terminal ">
<path d="M765.0 31h0.0"></path><path d="M793.5 31h0.0"></path><rect height="22" rx="10" ry="10" width="28.5" x="765.0" y="20"></rect><text x="779.25" y="35">;</text></g><path d="M793.5 31h10"></path><path d="M803.5 31h10"></path><g class="non-terminal ">
<path d="M813.5 31h0.0"></path><path d="M901.5 31h0.0"></path><rect height="22" width="88.0" x="813.5" y="20"></rect><text x="857.5" y="35">sequence</text></g><path d="M901.5 31h10"></path><path d="M911.5 31h10"></path><g class="terminal ">
<path d="M921.5 31h0.0"></path><path d="M1018.0 31h0.0"></path><rect height="22" rx="10" ry="10" width="96.5" x="921.5" y="20"></rect><text x="969.75" y="35">enddefine</text></g><path d="M1018.0 31h10"></path><path d="M 1028.0 31 h 20 m -10 -10 v 20 m 10 -20 v 20"></path></g></svg></div>
<div><svg class="railroad-diagram" height="122" viewBox="0 0 650.5 122" width="650.5" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
<g transform="translate(.5 .5)">
<style>/* <![CDATA[ */
	svg.railroad-diagram {
		background-color:hsl(30,20%,95%);
	}
	svg.railroad-diagram path {
		stroke-width:3;
		stroke:black;
		fill:rgba(0,0,0,0);
	}
	svg.railroad-diagram text {
		font:bold 14px monospace;
		text-anchor:middle;
	}
	svg.railroad-diagram text.label{
		text-anchor:start;
	}
	svg.railroad-diagram text.comment{
		font:italic 12px monospace;
	}
	svg.railroad-diagram rect{
		stroke-width:3;
		stroke:black;
		fill:hsl(120,100%,90%);
	}
	svg.railroad-diagram rect.group-box {
		stroke: gray;
		stroke-dasharray: 10 5;
		fill: none;
	}

/* ]]> */
</style><g>
<path d="M20 21v20m10 -20v20m-10 -10h20"></path></g><path d="M40 31h10"></path><g class="non-terminal ">
<path d="M50 31h0.0"></path><path d="M130.0 31h0.0"></path><text class="comment" x="90.0" y="36">Assignment</text></g><path d="M130 31h10"></path><g>
<path d="M140 31h0.0"></path><path d="M610.5 31h0.0"></path><path d="M140.0 31h20"></path><g>
<path d="M160.0 31h0.0"></path><path d="M590.5 31h0.0"></path><g class="non-terminal ">
<path d="M160.0 31h0.0"></path><path d="M265.0 31h0.0"></path><rect height="22" width="105.0" x="160.0" y="20"></rect><text x="212.5" y="35">expression</text></g><path d="M265.0 31h10"></path><g>
<path d="M275.0 31h0.0"></path><path d="M360.5 31h0.0"></path><path d="M275.0 31h20"></path><g class="terminal ">
<path d="M295.0 31h4.25"></path><path d="M336.25 31h4.25"></path><rect height="22" rx="10" ry="10" width="37.0" x="299.25" y="20"></rect><text x="317.75" y="35">-></text></g><path d="M340.5 31h20"></path><path d="M275.0 31a10 10 0 0 1 10 10v10a10 10 0 0 0 10 10"></path><g class="terminal ">
<path d="M295.0 61h0.0"></path><path d="M340.5 61h0.0"></path><rect height="22" rx="10" ry="10" width="45.5" x="295.0" y="50"></rect><text x="317.75" y="65">->></text></g><path d="M340.5 61a10 10 0 0 0 10 -10v-10a10 10 0 0 1 10 -10"></path></g><g>
<path d="M360.5 31h0.0"></path><path d="M590.5 31h0.0"></path><path d="M360.5 31h20"></path><g class="non-terminal ">
<path d="M380.5 31h51.0"></path><path d="M519.5 31h51.0"></path><rect height="22" width="88.0" x="431.5" y="20"></rect><text x="475.5" y="35">variable</text></g><path d="M570.5 31h20"></path><path d="M360.5 31a10 10 0 0 1 10 10v10a10 10 0 0 0 10 10"></path><g class="non-terminal ">
<path d="M380.5 61h0.0"></path><path d="M570.5 61h0.0"></path><rect height="22" width="190.0" x="380.5" y="50"></rect><text x="475.5" y="65">function application</text></g><path d="M570.5 61a10 10 0 0 0 10 -10v-10a10 10 0 0 1 10 -10"></path></g></g><path d="M590.5 31h20"></path><path d="M140.0 31a10 10 0 0 1 10 10v40a10 10 0 0 0 10 10"></path><g>
<path d="M160.0 91h67.5"></path><path d="M523.0 91h67.5"></path><g class="non-terminal ">
<path d="M227.5 91h0.0"></path><path d="M332.5 91h0.0"></path><rect height="22" width="105.0" x="227.5" y="80"></rect><text x="280.0" y="95">expression</text></g><path d="M332.5 91h10"></path><path d="M342.5 91h10"></path><g class="terminal ">
<path d="M352.5 91h0.0"></path><path d="M398.0 91h0.0"></path><rect height="22" rx="10" ry="10" width="45.5" x="352.5" y="80"></rect><text x="375.25" y="95">--></text></g><path d="M398.0 91h10"></path><path d="M408.0 91h10"></path><g class="non-terminal ">
<path d="M418.0 91h0.0"></path><path d="M523.0 91h0.0"></path><rect height="22" width="105.0" x="418.0" y="80"></rect><text x="470.5" y="95">expression</text></g></g><path d="M590.5 91a10 10 0 0 0 10 -10v-40a10 10 0 0 1 10 -10"></path></g><path d="M 610.5 31 h 20 m -10 -10 v 20 m 10 -20 v 20"></path></g></svg></div>
<div><svg class="railroad-diagram" height="152" viewBox="0 0 436.0 152" width="436.0" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
<g transform="translate(.5 .5)">
<style>/* <![CDATA[ */
	svg.railroad-diagram {
		background-color:hsl(30,20%,95%);
	}
	svg.railroad-diagram path {
		stroke-width:3;
		stroke:black;
		fill:rgba(0,0,0,0);
	}
	svg.railroad-diagram text {
		font:bold 14px monospace;
		text-anchor:middle;
	}
	svg.railroad-diagram text.label{
		text-anchor:start;
	}
	svg.railroad-diagram text.comment{
		font:italic 12px monospace;
	}
	svg.railroad-diagram rect{
		stroke-width:3;
		stroke:black;
		fill:hsl(120,100%,90%);
	}
	svg.railroad-diagram rect.group-box {
		stroke: gray;
		stroke-dasharray: 10 5;
		fill: none;
	}

/* ]]> */
</style><g>
<path d="M20 21v20m10 -20v20m-10 -10h20"></path></g><path d="M40 31h10"></path><g class="non-terminal ">
<path d="M50 31h0.0"></path><path d="M116.0 31h0.0"></path><text class="comment" x="83.0" y="36">Variable</text></g><path d="M116 31h10"></path><g>
<path d="M126 31h0.0"></path><path d="M396.0 31h0.0"></path><path d="M126.0 31h20"></path><g class="non-terminal ">
<path d="M146.0 31h88.0"></path><path d="M288.0 31h88.0"></path><rect height="22" width="54.0" x="234.0" y="20"></rect><text x="261.0" y="35">word</text></g><path d="M376.0 31h20"></path><path d="M126.0 31a10 10 0 0 1 10 10v10a10 10 0 0 0 10 10"></path><g>
<path d="M146.0 61h25.5"></path><path d="M350.5 61h25.5"></path><g class="terminal ">
<path d="M171.5 61h0.0"></path><path d="M234.0 61h0.0"></path><rect height="22" rx="10" ry="10" width="62.5" x="171.5" y="50"></rect><text x="202.75" y="65">nonop</text></g><path d="M234.0 61h10"></path><path d="M244.0 61h10"></path><g class="non-terminal ">
<path d="M254.0 61h0.0"></path><path d="M350.5 61h0.0"></path><rect height="22" width="96.5" x="254.0" y="50"></rect><text x="302.25" y="65">operation</text></g></g><path d="M376.0 61a10 10 0 0 0 10 -10v-10a10 10 0 0 1 10 -10"></path><path d="M126.0 31a10 10 0 0 1 10 10v40a10 10 0 0 0 10 10"></path><g>
<path d="M146.0 91h38.25"></path><path d="M337.75 91h38.25"></path><g class="terminal ">
<path d="M184.25 91h0.0"></path><path d="M255.25 91h0.0"></path><rect height="22" rx="10" ry="10" width="71.0" x="184.25" y="80"></rect><text x="219.75" y="95">nonmac</text></g><path d="M255.25 91h10"></path><path d="M265.25 91h10"></path><g class="non-terminal ">
<path d="M275.25 91h0.0"></path><path d="M337.75 91h0.0"></path><rect height="22" width="62.5" x="275.25" y="80"></rect><text x="306.5" y="95">macro</text></g></g><path d="M376.0 91a10 10 0 0 0 10 -10v-40a10 10 0 0 1 10 -10"></path><path d="M126.0 31a10 10 0 0 1 10 10v70a10 10 0 0 0 10 10"></path><g>
<path d="M146.0 121h0.0"></path><path d="M376.0 121h0.0"></path><g class="terminal ">
<path d="M146.0 121h0.0"></path><path d="M242.5 121h0.0"></path><rect height="22" rx="10" ry="10" width="96.5" x="146.0" y="110"></rect><text x="194.25" y="125">nonsyntax</text></g><path d="M242.5 121h10"></path><path d="M252.5 121h10"></path><g class="non-terminal ">
<path d="M262.5 121h0.0"></path><path d="M376.0 121h0.0"></path><rect height="22" width="113.5" x="262.5" y="110"></rect><text x="319.25" y="125">syntax word</text></g></g><path d="M376.0 121a10 10 0 0 0 10 -10v-70a10 10 0 0 1 10 -10"></path></g><path d="M 396.0 31 h 20 m -10 -10 v 20 m 10 -20 v 20"></path></g></svg></div>
<div><svg class="railroad-diagram" height="228" viewBox="0 0 612.5 228" width="612.5" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
<g transform="translate(.5 .5)">
<style>/* <![CDATA[ */
	svg.railroad-diagram {
		background-color:hsl(30,20%,95%);
	}
	svg.railroad-diagram path {
		stroke-width:3;
		stroke:black;
		fill:rgba(0,0,0,0);
	}
	svg.railroad-diagram text {
		font:bold 14px monospace;
		text-anchor:middle;
	}
	svg.railroad-diagram text.label{
		text-anchor:start;
	}
	svg.railroad-diagram text.comment{
		font:italic 12px monospace;
	}
	svg.railroad-diagram rect{
		stroke-width:3;
		stroke:black;
		fill:hsl(120,100%,90%);
	}
	svg.railroad-diagram rect.group-box {
		stroke: gray;
		stroke-dasharray: 10 5;
		fill: none;
	}

/* ]]> */
</style><g>
<path d="M20 21v20m10 -20v20m-10 -10h20"></path></g><path d="M40 31h10"></path><g class="non-terminal ">
<path d="M50 31h0.0"></path><path d="M137.0 31h0.0"></path><text class="comment" x="93.5" y="36">Declaration</text></g><path d="M137 31h10"></path><g>
<path d="M147 31h0.0"></path><path d="M572.5 31h0.0"></path><path d="M147.0 31h20"></path><g>
<path d="M167.0 31h0.0"></path><path d="M552.5 31h0.0"></path><g>
<path d="M167.0 31h0.0"></path><path d="M278.0 31h0.0"></path><path d="M167.0 31h20"></path><g>
<path d="M187.0 31h71.0"></path></g><path d="M258.0 31h20"></path><path d="M167.0 31a10 10 0 0 1 10 10v0a10 10 0 0 0 10 10"></path><g class="terminal ">
<path d="M187.0 51h0.0"></path><path d="M258.0 51h0.0"></path><rect height="22" rx="10" ry="10" width="71.0" x="187.0" y="40"></rect><text x="222.5" y="55">global</text></g><path d="M258.0 51a10 10 0 0 0 10 -10v0a10 10 0 0 1 10 -10"></path></g><g>
<path d="M278.0 31h0.0"></path><path d="M406.0 31h0.0"></path><path d="M278.0 31h20"></path><g class="terminal ">
<path d="M298.0 31h17.0"></path><path d="M369.0 31h17.0"></path><rect height="22" rx="10" ry="10" width="54.0" x="315.0" y="20"></rect><text x="342.0" y="35">vars</text></g><path d="M386.0 31h20"></path><path d="M278.0 31a10 10 0 0 1 10 10v10a10 10 0 0 0 10 10"></path><g class="terminal ">
<path d="M298.0 61h0.0"></path><path d="M386.0 61h0.0"></path><rect height="22" rx="10" ry="10" width="88.0" x="298.0" y="50"></rect><text x="342.0" y="65">constant</text></g><path d="M386.0 61a10 10 0 0 0 10 -10v-10a10 10 0 0 1 10 -10"></path></g><path d="M406.0 31h10"></path><g class="non-terminal ">
<path d="M416.0 31h0.0"></path><path d="M504.0 31h0.0"></path><rect height="22" width="88.0" x="416.0" y="20"></rect><text x="460.0" y="35">varslist</text></g><path d="M504.0 31h10"></path><path d="M514.0 31h10"></path><g class="terminal ">
<path d="M524.0 31h0.0"></path><path d="M552.5 31h0.0"></path><rect height="22" rx="10" ry="10" width="28.5" x="524.0" y="20"></rect><text x="538.25" y="35">;</text></g></g><path d="M552.5 31h20"></path><path d="M147.0 31a10 10 0 0 1 10 10v40a10 10 0 0 0 10 10"></path><g>
<path d="M167.0 91h70.25"></path><path d="M482.25 91h70.25"></path><g class="terminal ">
<path d="M237.25 91h0.0"></path><path d="M299.75 91h0.0"></path><rect height="22" rx="10" ry="10" width="62.5" x="237.25" y="80"></rect><text x="268.5" y="95">lvars</text></g><path d="M299.75 91h10"></path><path d="M309.75 91h10"></path><g>
<path d="M319.75 91h0.0"></path><path d="M433.75 91h0.0"></path><path d="M319.75 91h10"></path><g>
<path d="M329.75 91h0.0"></path><path d="M423.75 91h0.0"></path><path d="M329.75 91h20"></path><g class="terminal ">
<path d="M349.75 91h12.75"></path><path d="M391.0 91h12.75"></path><rect height="22" rx="10" ry="10" width="28.5" x="362.5" y="80"></rect><text x="376.75" y="95">,</text></g><path d="M403.75 91h20"></path><path d="M329.75 91a10 10 0 0 1 10 10v10a10 10 0 0 0 10 10"></path><g class="non-terminal ">
<path d="M349.75 121h0.0"></path><path d="M403.75 121h0.0"></path><rect height="22" width="54.0" x="349.75" y="110"></rect><text x="376.75" y="125">word</text></g><path d="M403.75 121a10 10 0 0 0 10 -10v-10a10 10 0 0 1 10 -10"></path></g><path d="M423.75 91h10"></path><path d="M329.75 91a10 10 0 0 0 -10 10v29a10 10 0 0 0 10 10"></path><g>
<path d="M329.75 140h94.0"></path></g><path d="M423.75 140a10 10 0 0 0 10 -10v-29a10 10 0 0 0 -10 -10"></path></g><path d="M433.75 91h10"></path><path d="M443.75 91h10"></path><g class="terminal ">
<path d="M453.75 91h0.0"></path><path d="M482.25 91h0.0"></path><rect height="22" rx="10" ry="10" width="28.5" x="453.75" y="80"></rect><text x="468.0" y="95">;</text></g></g><path d="M552.5 91a10 10 0 0 0 10 -10v-40a10 10 0 0 1 10 -10"></path><path d="M147.0 31a10 10 0 0 1 10 10v108a10 10 0 0 0 10 10"></path><g>
<path d="M167.0 159h66.0"></path><path d="M486.5 159h66.0"></path><g class="terminal ">
<path d="M233.0 159h0.0"></path><path d="M304.0 159h0.0"></path><rect height="22" rx="10" ry="10" width="71.0" x="233.0" y="148"></rect><text x="268.5" y="163">dlocal</text></g><path d="M304.0 159h10"></path><path d="M314.0 159h10"></path><g>
<path d="M324.0 159h0.0"></path><path d="M438.0 159h0.0"></path><path d="M324.0 159h10"></path><g>
<path d="M334.0 159h0.0"></path><path d="M428.0 159h0.0"></path><path d="M334.0 159h20"></path><g class="terminal ">
<path d="M354.0 159h12.75"></path><path d="M395.25 159h12.75"></path><rect height="22" rx="10" ry="10" width="28.5" x="366.75" y="148"></rect><text x="381.0" y="163">,</text></g><path d="M408.0 159h20"></path><path d="M334.0 159a10 10 0 0 1 10 10v10a10 10 0 0 0 10 10"></path><g class="non-terminal ">
<path d="M354.0 189h0.0"></path><path d="M408.0 189h0.0"></path><rect height="22" width="54.0" x="354.0" y="178"></rect><text x="381.0" y="193">word</text></g><path d="M408.0 189a10 10 0 0 0 10 -10v-10a10 10 0 0 1 10 -10"></path></g><path d="M428.0 159h10"></path><path d="M334.0 159a10 10 0 0 0 -10 10v29a10 10 0 0 0 10 10"></path><g>
<path d="M334.0 208h94.0"></path></g><path d="M428.0 208a10 10 0 0 0 10 -10v-29a10 10 0 0 0 -10 -10"></path></g><path d="M438.0 159h10"></path><path d="M448.0 159h10"></path><g class="terminal ">
<path d="M458.0 159h0.0"></path><path d="M486.5 159h0.0"></path><rect height="22" rx="10" ry="10" width="28.5" x="458.0" y="148"></rect><text x="472.25" y="163">;</text></g></g><path d="M552.5 159a10 10 0 0 0 10 -10v-108a10 10 0 0 1 10 -10"></path></g><path d="M 572.5 31 h 20 m -10 -10 v 20 m 10 -20 v 20"></path></g></svg></div>
<div><svg class="railroad-diagram" height="180" viewBox="0 0 520.5 180" width="520.5" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
<g transform="translate(.5 .5)">
<style>/* <![CDATA[ */
	svg.railroad-diagram {
		background-color:hsl(30,20%,95%);
	}
	svg.railroad-diagram path {
		stroke-width:3;
		stroke:black;
		fill:rgba(0,0,0,0);
	}
	svg.railroad-diagram text {
		font:bold 14px monospace;
		text-anchor:middle;
	}
	svg.railroad-diagram text.label{
		text-anchor:start;
	}
	svg.railroad-diagram text.comment{
		font:italic 12px monospace;
	}
	svg.railroad-diagram rect{
		stroke-width:3;
		stroke:black;
		fill:hsl(120,100%,90%);
	}
	svg.railroad-diagram rect.group-box {
		stroke: gray;
		stroke-dasharray: 10 5;
		fill: none;
	}

/* ]]> */
</style><g>
<path d="M20 21v20m10 -20v20m-10 -10h20"></path></g><path d="M40 31h10"></path><g class="non-terminal ">
<path d="M50 31h0.0"></path><path d="M116.0 31h0.0"></path><text class="comment" x="83.0" y="36">Varslist</text></g><path d="M116 31h10"></path><path d="M126 31h10"></path><g>
<path d="M136 31h0.0"></path><path d="M470.5 31h0.0"></path><path d="M136.0 31h10"></path><g>
<path d="M146.0 31h0.0"></path><path d="M460.5 31h0.0"></path><g>
<path d="M146.0 31h0.0"></path><path d="M260.0 31h0.0"></path><path d="M146.0 31h20"></path><g>
<path d="M166.0 31h74.0"></path></g><path d="M240.0 31h20"></path><path d="M146.0 31a10 10 0 0 1 10 10v0a10 10 0 0 0 10 10"></path><g>
<path d="M166.0 51h0.0"></path><path d="M240.0 51h0.0"></path><path d="M166.0 51h10"></path><g class="terminal ">
<path d="M176.0 51h12.75"></path><path d="M217.25 51h12.75"></path><rect height="22" rx="10" ry="10" width="28.5" x="188.75" y="40"></rect><text x="203.0" y="55">,</text></g><path d="M230.0 51h10"></path><path d="M176.0 51a10 10 0 0 0 -10 10v10a10 10 0 0 0 10 10"></path><g class="terminal ">
<path d="M176.0 81h0.0"></path><path d="M230.0 81h0.0"></path><rect height="22" rx="10" ry="10" width="54.0" x="176.0" y="70"></rect><text x="203.0" y="85">None</text></g><path d="M230.0 81a10 10 0 0 0 10 -10v-10a10 10 0 0 0 -10 -10"></path></g><path d="M240.0 51a10 10 0 0 0 10 -10v0a10 10 0 0 1 10 -10"></path></g><g>
<path d="M260.0 31h0.0"></path><path d="M396.5 31h0.0"></path><path d="M260.0 31h20"></path><g>
<path d="M280.0 31h96.5"></path></g><path d="M376.5 31h20"></path><path d="M260.0 31a10 10 0 0 1 10 10v0a10 10 0 0 0 10 10"></path><g class="terminal ">
<path d="M280.0 51h0.0"></path><path d="M376.5 51h0.0"></path><rect height="22" rx="10" ry="10" width="96.5" x="280.0" y="40"></rect><text x="328.25" y="55">procedure</text></g><path d="M376.5 51a10 10 0 0 0 10 -10v0a10 10 0 0 1 10 -10"></path><path d="M260.0 31a10 10 0 0 1 10 10v30a10 10 0 0 0 10 10"></path><g class="terminal ">
<path d="M280.0 81h17.0"></path><path d="M359.5 81h17.0"></path><rect height="22" rx="10" ry="10" width="62.5" x="297.0" y="70"></rect><text x="328.25" y="85">macro</text></g><path d="M376.5 81a10 10 0 0 0 10 -10v-30a10 10 0 0 1 10 -10"></path><path d="M260.0 31a10 10 0 0 1 10 10v60a10 10 0 0 0 10 10"></path><g class="terminal ">
<path d="M280.0 111h12.75"></path><path d="M363.75 111h12.75"></path><rect height="22" rx="10" ry="10" width="71.0" x="292.75" y="100"></rect><text x="328.25" y="115">syntax</text></g><path d="M376.5 111a10 10 0 0 0 10 -10v-60a10 10 0 0 1 10 -10"></path><path d="M260.0 31a10 10 0 0 1 10 10v90a10 10 0 0 0 10 10"></path><g class="non-terminal ">
<path d="M280.0 141h12.75"></path><path d="M363.75 141h12.75"></path><rect height="22" width="71.0" x="292.75" y="130"></rect><text x="328.25" y="145">number</text></g><path d="M376.5 141a10 10 0 0 0 10 -10v-90a10 10 0 0 1 10 -10"></path></g><path d="M396.5 31h10"></path><g class="non-terminal ">
<path d="M406.5 31h0.0"></path><path d="M460.5 31h0.0"></path><rect height="22" width="54.0" x="406.5" y="20"></rect><text x="433.5" y="35">word</text></g></g><path d="M460.5 31h10"></path><path d="M146.0 31a10 10 0 0 0 -10 10v109a10 10 0 0 0 10 10"></path><g>
<path d="M146.0 160h314.5"></path></g><path d="M460.5 160a10 10 0 0 0 10 -10v-109a10 10 0 0 0 -10 -10"></path></g><path d="M470.5 31h10"></path><path d="M 480.5 31 h 20 m -10 -10 v 20 m 10 -20 v 20"></path></g></svg></div>
<div><svg class="railroad-diagram" height="182" viewBox="0 0 311.0 182" width="311.0" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
<g transform="translate(.5 .5)">
<style>/* <![CDATA[ */
	svg.railroad-diagram {
		background-color:hsl(30,20%,95%);
	}
	svg.railroad-diagram path {
		stroke-width:3;
		stroke:black;
		fill:rgba(0,0,0,0);
	}
	svg.railroad-diagram text {
		font:bold 14px monospace;
		text-anchor:middle;
	}
	svg.railroad-diagram text.label{
		text-anchor:start;
	}
	svg.railroad-diagram text.comment{
		font:italic 12px monospace;
	}
	svg.railroad-diagram rect{
		stroke-width:3;
		stroke:black;
		fill:hsl(120,100%,90%);
	}
	svg.railroad-diagram rect.group-box {
		stroke: gray;
		stroke-dasharray: 10 5;
		fill: none;
	}

/* ]]> */
</style><g>
<path d="M20 21v20m10 -20v20m-10 -10h20"></path></g><path d="M40 31h10"></path><g class="non-terminal ">
<path d="M50 31h0.0"></path><path d="M116.0 31h0.0"></path><text class="comment" x="83.0" y="36">Sequence</text></g><path d="M116 31h10"></path><path d="M126 31h10"></path><g>
<path d="M136 31h0.0"></path><path d="M261.0 31h0.0"></path><path d="M136.0 31h10"></path><g class="non-terminal ">
<path d="M146.0 31h0.0"></path><path d="M251.0 31h0.0"></path><rect height="22" width="105.0" x="146.0" y="20"></rect><text x="198.5" y="35">expression</text></g><path d="M251.0 31h10"></path><path d="M146.0 31a10 10 0 0 0 -10 10v10a10 10 0 0 0 10 10"></path><g>
<path d="M146.0 61h9.75"></path><path d="M241.25 61h9.75"></path><path d="M155.75 61h20"></path><g class="terminal ">
<path d="M175.75 61h8.5"></path><path d="M212.75 61h8.5"></path><rect height="22" rx="10" ry="10" width="28.5" x="184.25" y="50"></rect><text x="198.5" y="65">,</text></g><path d="M221.25 61h20"></path><path d="M155.75 61a10 10 0 0 1 10 10v10a10 10 0 0 0 10 10"></path><g class="terminal ">
<path d="M175.75 91h8.5"></path><path d="M212.75 91h8.5"></path><rect height="22" rx="10" ry="10" width="28.5" x="184.25" y="80"></rect><text x="198.5" y="95">;</text></g><path d="M221.25 91a10 10 0 0 0 10 -10v-10a10 10 0 0 1 10 -10"></path><path d="M155.75 61a10 10 0 0 1 10 10v40a10 10 0 0 0 10 10"></path><g class="terminal ">
<path d="M175.75 121h4.25"></path><path d="M217.0 121h4.25"></path><rect height="22" rx="10" ry="10" width="37.0" x="180.0" y="110"></rect><text x="198.5" y="125">=></text></g><path d="M221.25 121a10 10 0 0 0 10 -10v-40a10 10 0 0 1 10 -10"></path><path d="M155.75 61a10 10 0 0 1 10 10v70a10 10 0 0 0 10 10"></path><g class="terminal ">
<path d="M175.75 151h0.0"></path><path d="M221.25 151h0.0"></path><rect height="22" rx="10" ry="10" width="45.5" x="175.75" y="140"></rect><text x="198.5" y="155">==></text></g><path d="M221.25 151a10 10 0 0 0 10 -10v-70a10 10 0 0 1 10 -10"></path></g><path d="M251.0 61a10 10 0 0 0 10 -10v-10a10 10 0 0 0 -10 -10"></path></g><path d="M261.0 31h10"></path><path d="M 271.0 31 h 20 m -10 -10 v 20 m 10 -20 v 20"></path></g></svg></div>
<div><svg class="railroad-diagram" height="62" viewBox="0 0 460.5 62" width="460.5" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
<g transform="translate(.5 .5)">
<style>/* <![CDATA[ */
	svg.railroad-diagram {
		background-color:hsl(30,20%,95%);
	}
	svg.railroad-diagram path {
		stroke-width:3;
		stroke:black;
		fill:rgba(0,0,0,0);
	}
	svg.railroad-diagram text {
		font:bold 14px monospace;
		text-anchor:middle;
	}
	svg.railroad-diagram text.label{
		text-anchor:start;
	}
	svg.railroad-diagram text.comment{
		font:italic 12px monospace;
	}
	svg.railroad-diagram rect{
		stroke-width:3;
		stroke:black;
		fill:hsl(120,100%,90%);
	}
	svg.railroad-diagram rect.group-box {
		stroke: gray;
		stroke-dasharray: 10 5;
		fill: none;
	}

/* ]]> */
</style><g>
<path d="M20 21v20m10 -20v20m-10 -10h20"></path></g><path d="M40 31h10"></path><g class="non-terminal ">
<path d="M50 31h0.0"></path><path d="M95.0 31h0.0"></path><text class="comment" x="72.5" y="36">Block</text></g><path d="M95 31h10"></path><path d="M105 31h10"></path><g class="terminal ">
<path d="M115 31h0.0"></path><path d="M186.0 31h0.0"></path><rect height="22" rx="10" ry="10" width="71.0" x="115.0" y="20"></rect><text x="150.5" y="35">lblock</text></g><path d="M186.0 31h10"></path><path d="M196.0 31h10"></path><g class="non-terminal ">
<path d="M206.0 31h0.0"></path><path d="M294.0 31h0.0"></path><rect height="22" width="88.0" x="206.0" y="20"></rect><text x="250.0" y="35">sequence</text></g><path d="M294.0 31h10"></path><path d="M304.0 31h10"></path><g class="terminal ">
<path d="M314.0 31h0.0"></path><path d="M410.5 31h0.0"></path><rect height="22" rx="10" ry="10" width="96.5" x="314.0" y="20"></rect><text x="362.25" y="35">endlblock</text></g><path d="M410.5 31h10"></path><path d="M 420.5 31 h 20 m -10 -10 v 20 m 10 -20 v 20"></path></g></svg></div>
<div><svg class="railroad-diagram" height="92" viewBox="0 0 270.0 92" width="270.0" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
<g transform="translate(.5 .5)">
<style>/* <![CDATA[ */
	svg.railroad-diagram {
		background-color:hsl(30,20%,95%);
	}
	svg.railroad-diagram path {
		stroke-width:3;
		stroke:black;
		fill:rgba(0,0,0,0);
	}
	svg.railroad-diagram text {
		font:bold 14px monospace;
		text-anchor:middle;
	}
	svg.railroad-diagram text.label{
		text-anchor:start;
	}
	svg.railroad-diagram text.comment{
		font:italic 12px monospace;
	}
	svg.railroad-diagram rect{
		stroke-width:3;
		stroke:black;
		fill:hsl(120,100%,90%);
	}
	svg.railroad-diagram rect.group-box {
		stroke: gray;
		stroke-dasharray: 10 5;
		fill: none;
	}

/* ]]> */
</style><g>
<path d="M20 21v20m10 -20v20m-10 -10h20"></path></g><path d="M40 31h10"></path><g class="non-terminal ">
<path d="M50 31h0.0"></path><path d="M109.0 31h0.0"></path><text class="comment" x="79.5" y="36">Literal</text></g><path d="M109 31h10"></path><g>
<path d="M119 31h0.0"></path><path d="M230.0 31h0.0"></path><path d="M119.0 31h20"></path><g class="non-terminal ">
<path d="M139.0 31h0.0"></path><path d="M210.0 31h0.0"></path><rect height="22" width="71.0" x="139.0" y="20"></rect><text x="174.5" y="35">number</text></g><path d="M210.0 31h20"></path><path d="M119.0 31a10 10 0 0 1 10 10v10a10 10 0 0 0 10 10"></path><g class="non-terminal ">
<path d="M139.0 61h0.0"></path><path d="M210.0 61h0.0"></path><rect height="22" width="71.0" x="139.0" y="50"></rect><text x="174.5" y="65">string</text></g><path d="M210.0 61a10 10 0 0 0 10 -10v-10a10 10 0 0 1 10 -10"></path></g><path d="M 230.0 31 h 20 m -10 -10 v 20 m 10 -20 v 20"></path></g></svg></div>
<div><svg class="railroad-diagram" height="122" viewBox="0 0 377.5 122" width="377.5" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
<g transform="translate(.5 .5)">
<style>/* <![CDATA[ */
	svg.railroad-diagram {
		background-color:hsl(30,20%,95%);
	}
	svg.railroad-diagram path {
		stroke-width:3;
		stroke:black;
		fill:rgba(0,0,0,0);
	}
	svg.railroad-diagram text {
		font:bold 14px monospace;
		text-anchor:middle;
	}
	svg.railroad-diagram text.label{
		text-anchor:start;
	}
	svg.railroad-diagram text.comment{
		font:italic 12px monospace;
	}
	svg.railroad-diagram rect{
		stroke-width:3;
		stroke:black;
		fill:hsl(120,100%,90%);
	}
	svg.railroad-diagram rect.group-box {
		stroke: gray;
		stroke-dasharray: 10 5;
		fill: none;
	}

/* ]]> */
</style><g>
<path d="M20 21v20m10 -20v20m-10 -10h20"></path></g><path d="M40 31h10"></path><g class="non-terminal ">
<path d="M50 31h0.0"></path><path d="M123.0 31h0.0"></path><text class="comment" x="86.5" y="36">Construct</text></g><path d="M123 31h10"></path><g>
<path d="M133 31h0.0"></path><path d="M337.5 31h0.0"></path><path d="M133.0 31h20"></path><g class="non-terminal ">
<path d="M153.0 31h12.75"></path><path d="M304.75 31h12.75"></path><rect height="22" width="139.0" x="165.75" y="20"></rect><text x="235.25" y="35">list construct</text></g><path d="M317.5 31h20"></path><path d="M133.0 31a10 10 0 0 1 10 10v10a10 10 0 0 0 10 10"></path><g class="non-terminal ">
<path d="M153.0 61h0.0"></path><path d="M317.5 61h0.0"></path><rect height="22" width="164.5" x="153.0" y="50"></rect><text x="235.25" y="65">pattern construct</text></g><path d="M317.5 61a10 10 0 0 0 10 -10v-10a10 10 0 0 1 10 -10"></path><path d="M133.0 31a10 10 0 0 1 10 10v40a10 10 0 0 0 10 10"></path><g class="non-terminal ">
<path d="M153.0 91h4.25"></path><path d="M313.25 91h4.25"></path><rect height="22" width="156.0" x="157.25" y="80"></rect><text x="235.25" y="95">vector construct</text></g><path d="M317.5 91a10 10 0 0 0 10 -10v-40a10 10 0 0 1 10 -10"></path></g><path d="M 337.5 31 h 20 m -10 -10 v 20 m 10 -20 v 20"></path></g></svg></div>
<div><svg class="railroad-diagram" height="112" viewBox="0 0 501.0 112" width="501.0" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
<g transform="translate(.5 .5)">
<style>/* <![CDATA[ */
	svg.railroad-diagram {
		background-color:hsl(30,20%,95%);
	}
	svg.railroad-diagram path {
		stroke-width:3;
		stroke:black;
		fill:rgba(0,0,0,0);
	}
	svg.railroad-diagram text {
		font:bold 14px monospace;
		text-anchor:middle;
	}
	svg.railroad-diagram text.label{
		text-anchor:start;
	}
	svg.railroad-diagram text.comment{
		font:italic 12px monospace;
	}
	svg.railroad-diagram rect{
		stroke-width:3;
		stroke:black;
		fill:hsl(120,100%,90%);
	}
	svg.railroad-diagram rect.group-box {
		stroke: gray;
		stroke-dasharray: 10 5;
		fill: none;
	}

/* ]]> */
</style><g>
<path d="M20 21v20m10 -20v20m-10 -10h20"></path></g><path d="M40 31h10"></path><g class="non-terminal ">
<path d="M50 31h0.0"></path><path d="M172.0 31h0.0"></path><text class="comment" x="111.0" y="36">Vector construct</text></g><path d="M172 31h10"></path><path d="M182 31h10"></path><g class="terminal ">
<path d="M192 31h0.0"></path><path d="M220.5 31h0.0"></path><rect height="22" rx="10" ry="10" width="28.5" x="192.0" y="20"></rect><text x="206.25" y="35">{</text></g><path d="M220.5 31h10"></path><g>
<path d="M230.5 31h0.0"></path><path d="M412.5 31h0.0"></path><path d="M230.5 31h20"></path><g>
<path d="M250.5 31h142.0"></path></g><path d="M392.5 31h20"></path><path d="M230.5 31a10 10 0 0 1 10 10v0a10 10 0 0 0 10 10"></path><g>
<path d="M250.5 51h0.0"></path><path d="M392.5 51h0.0"></path><path d="M250.5 51h10"></path><g class="non-terminal ">
<path d="M260.5 51h0.0"></path><path d="M382.5 51h0.0"></path><rect height="22" width="122.0" x="260.5" y="40"></rect><text x="321.5" y="55">list segment</text></g><path d="M382.5 51h10"></path><path d="M260.5 51a10 10 0 0 0 -10 10v10a10 10 0 0 0 10 10"></path><g class="terminal ">
<path d="M260.5 81h34.0"></path><path d="M348.5 81h34.0"></path><rect height="22" rx="10" ry="10" width="54.0" x="294.5" y="70"></rect><text x="321.5" y="85">None</text></g><path d="M382.5 81a10 10 0 0 0 10 -10v-10a10 10 0 0 0 -10 -10"></path></g><path d="M392.5 51a10 10 0 0 0 10 -10v0a10 10 0 0 1 10 -10"></path></g><path d="M412.5 31h10"></path><g class="terminal ">
<path d="M422.5 31h0.0"></path><path d="M451.0 31h0.0"></path><rect height="22" rx="10" ry="10" width="28.5" x="422.5" y="20"></rect><text x="436.75" y="35">}</text></g><path d="M451.0 31h10"></path><path d="M 461.0 31 h 20 m -10 -10 v 20 m 10 -20 v 20"></path></g></svg></div>
<div><svg class="railroad-diagram" height="112" viewBox="0 0 487.0 112" width="487.0" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
<g transform="translate(.5 .5)">
<style>/* <![CDATA[ */
	svg.railroad-diagram {
		background-color:hsl(30,20%,95%);
	}
	svg.railroad-diagram path {
		stroke-width:3;
		stroke:black;
		fill:rgba(0,0,0,0);
	}
	svg.railroad-diagram text {
		font:bold 14px monospace;
		text-anchor:middle;
	}
	svg.railroad-diagram text.label{
		text-anchor:start;
	}
	svg.railroad-diagram text.comment{
		font:italic 12px monospace;
	}
	svg.railroad-diagram rect{
		stroke-width:3;
		stroke:black;
		fill:hsl(120,100%,90%);
	}
	svg.railroad-diagram rect.group-box {
		stroke: gray;
		stroke-dasharray: 10 5;
		fill: none;
	}

/* ]]> */
</style><g>
<path d="M20 21v20m10 -20v20m-10 -10h20"></path></g><path d="M40 31h10"></path><g class="non-terminal ">
<path d="M50 31h0.0"></path><path d="M158.0 31h0.0"></path><text class="comment" x="104.0" y="36">List construct</text></g><path d="M158 31h10"></path><path d="M168 31h10"></path><g class="terminal ">
<path d="M178 31h0.0"></path><path d="M206.5 31h0.0"></path><rect height="22" rx="10" ry="10" width="28.5" x="178.0" y="20"></rect><text x="192.25" y="35">&#91;</text></g><path d="M206.5 31h10"></path><g>
<path d="M216.5 31h0.0"></path><path d="M398.5 31h0.0"></path><path d="M216.5 31h20"></path><g>
<path d="M236.5 31h142.0"></path></g><path d="M378.5 31h20"></path><path d="M216.5 31a10 10 0 0 1 10 10v0a10 10 0 0 0 10 10"></path><g>
<path d="M236.5 51h0.0"></path><path d="M378.5 51h0.0"></path><path d="M236.5 51h10"></path><g class="non-terminal ">
<path d="M246.5 51h0.0"></path><path d="M368.5 51h0.0"></path><rect height="22" width="122.0" x="246.5" y="40"></rect><text x="307.5" y="55">list segment</text></g><path d="M368.5 51h10"></path><path d="M246.5 51a10 10 0 0 0 -10 10v10a10 10 0 0 0 10 10"></path><g class="terminal ">
<path d="M246.5 81h34.0"></path><path d="M334.5 81h34.0"></path><rect height="22" rx="10" ry="10" width="54.0" x="280.5" y="70"></rect><text x="307.5" y="85">None</text></g><path d="M368.5 81a10 10 0 0 0 10 -10v-10a10 10 0 0 0 -10 -10"></path></g><path d="M378.5 51a10 10 0 0 0 10 -10v0a10 10 0 0 1 10 -10"></path></g><path d="M398.5 31h10"></path><g class="terminal ">
<path d="M408.5 31h0.0"></path><path d="M437.0 31h0.0"></path><rect height="22" rx="10" ry="10" width="28.5" x="408.5" y="20"></rect><text x="422.75" y="35">&#93;</text></g><path d="M437.0 31h10"></path><path d="M 447.0 31 h 20 m -10 -10 v 20 m 10 -20 v 20"></path></g></svg></div>
<div><svg class="railroad-diagram" height="112" viewBox="0 0 533.5 112" width="533.5" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
<g transform="translate(.5 .5)">
<style>/* <![CDATA[ */
	svg.railroad-diagram {
		background-color:hsl(30,20%,95%);
	}
	svg.railroad-diagram path {
		stroke-width:3;
		stroke:black;
		fill:rgba(0,0,0,0);
	}
	svg.railroad-diagram text {
		font:bold 14px monospace;
		text-anchor:middle;
	}
	svg.railroad-diagram text.label{
		text-anchor:start;
	}
	svg.railroad-diagram text.comment{
		font:italic 12px monospace;
	}
	svg.railroad-diagram rect{
		stroke-width:3;
		stroke:black;
		fill:hsl(120,100%,90%);
	}
	svg.railroad-diagram rect.group-box {
		stroke: gray;
		stroke-dasharray: 10 5;
		fill: none;
	}

/* ]]> */
</style><g>
<path d="M20 21v20m10 -20v20m-10 -10h20"></path></g><path d="M40 31h10"></path><g class="non-terminal ">
<path d="M50 31h0.0"></path><path d="M179.0 31h0.0"></path><text class="comment" x="114.5" y="36">Pattern construct</text></g><path d="M179 31h10"></path><path d="M189 31h10"></path><g class="terminal ">
<path d="M199 31h0.0"></path><path d="M227.5 31h0.0"></path><rect height="22" rx="10" ry="10" width="28.5" x="199.0" y="20"></rect><text x="213.25" y="35">&#91;</text></g><path d="M227.5 31h10"></path><g>
<path d="M237.5 31h0.0"></path><path d="M445.0 31h0.0"></path><path d="M237.5 31h20"></path><g>
<path d="M257.5 31h167.5"></path></g><path d="M425.0 31h20"></path><path d="M237.5 31a10 10 0 0 1 10 10v0a10 10 0 0 0 10 10"></path><g>
<path d="M257.5 51h0.0"></path><path d="M425.0 51h0.0"></path><path d="M257.5 51h10"></path><g class="non-terminal ">
<path d="M267.5 51h0.0"></path><path d="M415.0 51h0.0"></path><rect height="22" width="147.5" x="267.5" y="40"></rect><text x="341.25" y="55">pattern segment</text></g><path d="M415.0 51h10"></path><path d="M267.5 51a10 10 0 0 0 -10 10v10a10 10 0 0 0 10 10"></path><g class="terminal ">
<path d="M267.5 81h46.75"></path><path d="M368.25 81h46.75"></path><rect height="22" rx="10" ry="10" width="54.0" x="314.25" y="70"></rect><text x="341.25" y="85">None</text></g><path d="M415.0 81a10 10 0 0 0 10 -10v-10a10 10 0 0 0 -10 -10"></path></g><path d="M425.0 51a10 10 0 0 0 10 -10v0a10 10 0 0 1 10 -10"></path></g><path d="M445.0 31h10"></path><g class="terminal ">
<path d="M455.0 31h0.0"></path><path d="M483.5 31h0.0"></path><rect height="22" rx="10" ry="10" width="28.5" x="455.0" y="20"></rect><text x="469.25" y="35">&#93;</text></g><path d="M483.5 31h10"></path><path d="M 493.5 31 h 20 m -10 -10 v 20 m 10 -20 v 20"></path></g></svg></div>
<div><svg class="railroad-diagram" height="212" viewBox="0 0 536.0 212" width="536.0" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
<g transform="translate(.5 .5)">
<style>/* <![CDATA[ */
	svg.railroad-diagram {
		background-color:hsl(30,20%,95%);
	}
	svg.railroad-diagram path {
		stroke-width:3;
		stroke:black;
		fill:rgba(0,0,0,0);
	}
	svg.railroad-diagram text {
		font:bold 14px monospace;
		text-anchor:middle;
	}
	svg.railroad-diagram text.label{
		text-anchor:start;
	}
	svg.railroad-diagram text.comment{
		font:italic 12px monospace;
	}
	svg.railroad-diagram rect{
		stroke-width:3;
		stroke:black;
		fill:hsl(120,100%,90%);
	}
	svg.railroad-diagram rect.group-box {
		stroke: gray;
		stroke-dasharray: 10 5;
		fill: none;
	}

/* ]]> */
</style><g>
<path d="M20 21v20m10 -20v20m-10 -10h20"></path></g><path d="M40 31h10"></path><g class="non-terminal ">
<path d="M50 31h0.0"></path><path d="M144.0 31h0.0"></path><text class="comment" x="97.0" y="36">List segment</text></g><path d="M144 31h10"></path><g>
<path d="M154 31h0.0"></path><path d="M496.0 31h0.0"></path><path d="M154.0 31h20"></path><g>
<path d="M174.0 31h58.5"></path><path d="M417.5 31h58.5"></path><g class="terminal ">
<path d="M232.5 31h0.0"></path><path d="M261.0 31h0.0"></path><rect height="22" rx="10" ry="10" width="28.5" x="232.5" y="20"></rect><text x="246.75" y="35">%</text></g><path d="M261.0 31h10"></path><path d="M271.0 31h10"></path><g class="non-terminal ">
<path d="M281.0 31h0.0"></path><path d="M369.0 31h0.0"></path><rect height="22" width="88.0" x="281.0" y="20"></rect><text x="325.0" y="35">sequence</text></g><path d="M369.0 31h10"></path><path d="M379.0 31h10"></path><g class="terminal ">
<path d="M389.0 31h0.0"></path><path d="M417.5 31h0.0"></path><rect height="22" rx="10" ry="10" width="28.5" x="389.0" y="20"></rect><text x="403.25" y="35">%</text></g></g><path d="M476.0 31h20"></path><path d="M154.0 31a10 10 0 0 1 10 10v10a10 10 0 0 0 10 10"></path><g class="non-terminal ">
<path d="M174.0 61h124.0"></path><path d="M352.0 61h124.0"></path><rect height="22" width="54.0" x="298.0" y="50"></rect><text x="325.0" y="65">word</text></g><path d="M476.0 61a10 10 0 0 0 10 -10v-10a10 10 0 0 1 10 -10"></path><path d="M154.0 31a10 10 0 0 1 10 10v40a10 10 0 0 0 10 10"></path><g class="non-terminal ">
<path d="M174.0 91h111.25"></path><path d="M364.75 91h111.25"></path><rect height="22" width="79.5" x="285.25" y="80"></rect><text x="325.0" y="95">literal</text></g><path d="M476.0 91a10 10 0 0 0 10 -10v-40a10 10 0 0 1 10 -10"></path><path d="M154.0 31a10 10 0 0 1 10 10v70a10 10 0 0 0 10 10"></path><g class="non-terminal ">
<path d="M174.0 121h102.75"></path><path d="M373.25 121h102.75"></path><rect height="22" width="96.5" x="276.75" y="110"></rect><text x="325.0" y="125">construct</text></g><path d="M476.0 121a10 10 0 0 0 10 -10v-70a10 10 0 0 1 10 -10"></path><path d="M154.0 31a10 10 0 0 1 10 10v100a10 10 0 0 0 10 10"></path><g>
<path d="M174.0 151h0.0"></path><path d="M476.0 151h0.0"></path><g>
<path d="M174.0 151h0.0"></path><path d="M251.0 151h0.0"></path><path d="M174.0 151h20"></path><g class="terminal ">
<path d="M194.0 151h4.25"></path><path d="M226.75 151h4.25"></path><rect height="22" rx="10" ry="10" width="28.5" x="198.25" y="140"></rect><text x="212.5" y="155">^</text></g><path d="M231.0 151h20"></path><path d="M174.0 151a10 10 0 0 1 10 10v10a10 10 0 0 0 10 10"></path><g class="terminal ">
<path d="M194.0 181h0.0"></path><path d="M231.0 181h0.0"></path><rect height="22" rx="10" ry="10" width="37.0" x="194.0" y="170"></rect><text x="212.5" y="185">^^</text></g><path d="M231.0 181a10 10 0 0 0 10 -10v-10a10 10 0 0 1 10 -10"></path></g><g>
<path d="M251.0 151h0.0"></path><path d="M476.0 151h0.0"></path><path d="M251.0 151h20"></path><g class="non-terminal ">
<path d="M271.0 151h65.5"></path><path d="M390.5 151h65.5"></path><rect height="22" width="54.0" x="336.5" y="140"></rect><text x="363.5" y="155">word</text></g><path d="M456.0 151h20"></path><path d="M251.0 151a10 10 0 0 1 10 10v10a10 10 0 0 0 10 10"></path><g>
<path d="M271.0 181h0.0"></path><path d="M456.0 181h0.0"></path><g class="terminal ">
<path d="M271.0 181h0.0"></path><path d="M299.5 181h0.0"></path><rect height="22" rx="10" ry="10" width="28.5" x="271.0" y="170"></rect><text x="285.25" y="185">(</text></g><path d="M299.5 181h10"></path><path d="M309.5 181h10"></path><g class="non-terminal ">
<path d="M319.5 181h0.0"></path><path d="M407.5 181h0.0"></path><rect height="22" width="88.0" x="319.5" y="170"></rect><text x="363.5" y="185">sequence</text></g><path d="M407.5 181h10"></path><path d="M417.5 181h10"></path><g class="terminal ">
<path d="M427.5 181h0.0"></path><path d="M456.0 181h0.0"></path><rect height="22" rx="10" ry="10" width="28.5" x="427.5" y="170"></rect><text x="441.75" y="185">)</text></g></g><path d="M456.0 181a10 10 0 0 0 10 -10v-10a10 10 0 0 1 10 -10"></path></g></g><path d="M476.0 151a10 10 0 0 0 10 -10v-100a10 10 0 0 1 10 -10"></path></g><path d="M 496.0 31 h 20 m -10 -10 v 20 m 10 -20 v 20"></path></g></svg></div>
<div><svg class="railroad-diagram" height="232" viewBox="0 0 646.5 232" width="646.5" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
<g transform="translate(.5 .5)">
<style>/* <![CDATA[ */
	svg.railroad-diagram {
		background-color:hsl(30,20%,95%);
	}
	svg.railroad-diagram path {
		stroke-width:3;
		stroke:black;
		fill:rgba(0,0,0,0);
	}
	svg.railroad-diagram text {
		font:bold 14px monospace;
		text-anchor:middle;
	}
	svg.railroad-diagram text.label{
		text-anchor:start;
	}
	svg.railroad-diagram text.comment{
		font:italic 12px monospace;
	}
	svg.railroad-diagram rect{
		stroke-width:3;
		stroke:black;
		fill:hsl(120,100%,90%);
	}
	svg.railroad-diagram rect.group-box {
		stroke: gray;
		stroke-dasharray: 10 5;
		fill: none;
	}

/* ]]> */
</style><g>
<path d="M20 21v20m10 -20v20m-10 -10h20"></path></g><path d="M40 31h10"></path><g class="non-terminal ">
<path d="M50 31h0.0"></path><path d="M165.0 31h0.0"></path><text class="comment" x="107.5" y="36">Pattern segment</text></g><path d="M165 31h10"></path><g>
<path d="M175 31h0.0"></path><path d="M606.5 31h0.0"></path><path d="M175.0 31h20"></path><g class="non-terminal ">
<path d="M195.0 31h134.75"></path><path d="M451.75 31h134.75"></path><rect height="22" width="122.0" x="329.75" y="20"></rect><text x="390.75" y="35">list segment</text></g><path d="M586.5 31h20"></path><path d="M175.0 31a10 10 0 0 1 10 10v10a10 10 0 0 0 10 10"></path><g>
<path d="M195.0 61h0.0"></path><path d="M586.5 61h0.0"></path><g>
<path d="M195.0 61h0.0"></path><path d="M272.0 61h0.0"></path><path d="M195.0 61h20"></path><g class="terminal ">
<path d="M215.0 61h4.25"></path><path d="M247.75 61h4.25"></path><rect height="22" rx="10" ry="10" width="28.5" x="219.25" y="50"></rect><text x="233.5" y="65">?</text></g><path d="M252.0 61h20"></path><path d="M195.0 61a10 10 0 0 1 10 10v10a10 10 0 0 0 10 10"></path><g class="terminal ">
<path d="M215.0 91h0.0"></path><path d="M252.0 91h0.0"></path><rect height="22" rx="10" ry="10" width="37.0" x="215.0" y="80"></rect><text x="233.5" y="95">??</text></g><path d="M252.0 91a10 10 0 0 0 10 -10v-10a10 10 0 0 1 10 -10"></path></g><path d="M272.0 61h10"></path><g class="non-terminal ">
<path d="M282.0 61h0.0"></path><path d="M336.0 61h0.0"></path><rect height="22" width="54.0" x="282.0" y="50"></rect><text x="309.0" y="65">word</text></g><path d="M336.0 61h10"></path><g>
<path d="M346.0 61h0.0"></path><path d="M586.5 61h0.0"></path><path d="M346.0 61h20"></path><g>
<path d="M366.0 61h200.5"></path></g><path d="M566.5 61h20"></path><path d="M346.0 61a10 10 0 0 1 10 10v0a10 10 0 0 0 10 10"></path><g>
<path d="M366.0 81h0.0"></path><path d="M566.5 81h0.0"></path><g class="terminal ">
<path d="M366.0 81h0.0"></path><path d="M394.5 81h0.0"></path><rect height="22" rx="10" ry="10" width="28.5" x="366.0" y="70"></rect><text x="380.25" y="85">:</text></g><path d="M394.5 81h10"></path><g>
<path d="M404.5 81h0.0"></path><path d="M566.5 81h0.0"></path><path d="M404.5 81h20"></path><g class="non-terminal ">
<path d="M424.5 81h21.25"></path><path d="M525.25 81h21.25"></path><rect height="22" width="79.5" x="445.75" y="70"></rect><text x="485.5" y="85">integer</text></g><path d="M546.5 81h20"></path><path d="M404.5 81a10 10 0 0 1 10 10v10a10 10 0 0 0 10 10"></path><g class="non-terminal ">
<path d="M424.5 111h34.0"></path><path d="M512.5 111h34.0"></path><rect height="22" width="54.0" x="458.5" y="100"></rect><text x="485.5" y="115">word</text></g><path d="M546.5 111a10 10 0 0 0 10 -10v-10a10 10 0 0 1 10 -10"></path><path d="M404.5 81a10 10 0 0 1 10 10v40a10 10 0 0 0 10 10"></path><g class="non-terminal ">
<path d="M424.5 141h0.0"></path><path d="M546.5 141h0.0"></path><rect height="22" width="122.0" x="424.5" y="130"></rect><text x="485.5" y="145">list segment</text></g><path d="M546.5 141a10 10 0 0 0 10 -10v-40a10 10 0 0 1 10 -10"></path></g></g><path d="M566.5 81a10 10 0 0 0 10 -10v0a10 10 0 0 1 10 -10"></path></g></g><path d="M586.5 61a10 10 0 0 0 10 -10v-10a10 10 0 0 1 10 -10"></path><path d="M175.0 31a10 10 0 0 1 10 10v120a10 10 0 0 0 10 10"></path><g class="terminal ">
<path d="M195.0 171h181.5"></path><path d="M405.0 171h181.5"></path><rect height="22" rx="10" ry="10" width="28.5" x="376.5" y="160"></rect><text x="390.75" y="175">=</text></g><path d="M586.5 171a10 10 0 0 0 10 -10v-120a10 10 0 0 1 10 -10"></path><path d="M175.0 31a10 10 0 0 1 10 10v150a10 10 0 0 0 10 10"></path><g class="terminal ">
<path d="M195.0 201h177.25"></path><path d="M409.25 201h177.25"></path><rect height="22" rx="10" ry="10" width="37.0" x="372.25" y="190"></rect><text x="390.75" y="205">==</text></g><path d="M586.5 201a10 10 0 0 0 10 -10v-150a10 10 0 0 1 10 -10"></path></g><path d="M 606.5 31 h 20 m -10 -10 v 20 m 10 -20 v 20"></path></g></svg></div>
<div><svg class="railroad-diagram" height="82" viewBox="0 0 336.0 82" width="336.0" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
<g transform="translate(.5 .5)">
<style>/* <![CDATA[ */
	svg.railroad-diagram {
		background-color:hsl(30,20%,95%);
	}
	svg.railroad-diagram path {
		stroke-width:3;
		stroke:black;
		fill:rgba(0,0,0,0);
	}
	svg.railroad-diagram text {
		font:bold 14px monospace;
		text-anchor:middle;
	}
	svg.railroad-diagram text.label{
		text-anchor:start;
	}
	svg.railroad-diagram text.comment{
		font:italic 12px monospace;
	}
	svg.railroad-diagram rect{
		stroke-width:3;
		stroke:black;
		fill:hsl(120,100%,90%);
	}
	svg.railroad-diagram rect.group-box {
		stroke: gray;
		stroke-dasharray: 10 5;
		fill: none;
	}

/* ]]> */
</style><g>
<path d="M20 21v20m10 -20v20m-10 -10h20"></path></g><path d="M40 31h10"></path><g class="non-terminal ">
<path d="M50 31h0.0"></path><path d="M95.0 31h0.0"></path><text class="comment" x="72.5" y="36">Label</text></g><path d="M95 31h10"></path><path d="M105 31h10"></path><g class="non-terminal ">
<path d="M115 31h0.0"></path><path d="M169.0 31h0.0"></path><rect height="22" width="54.0" x="115.0" y="20"></rect><text x="142.0" y="35">word</text></g><path d="M169.0 31h10"></path><path d="M179.0 31h10"></path><g class="terminal ">
<path d="M189.0 31h0.0"></path><path d="M217.5 31h0.0"></path><rect height="22" rx="10" ry="10" width="28.5" x="189.0" y="20"></rect><text x="203.25" y="35">:</text></g><path d="M217.5 31h10"></path><g>
<path d="M227.5 31h0.0"></path><path d="M296.0 31h0.0"></path><path d="M227.5 31h20"></path><g>
<path d="M247.5 31h28.5"></path></g><path d="M276.0 31h20"></path><path d="M227.5 31a10 10 0 0 1 10 10v0a10 10 0 0 0 10 10"></path><g class="terminal ">
<path d="M247.5 51h0.0"></path><path d="M276.0 51h0.0"></path><rect height="22" rx="10" ry="10" width="28.5" x="247.5" y="40"></rect><text x="261.75" y="55">&#42;</text></g><path d="M276.0 51a10 10 0 0 0 10 -10v0a10 10 0 0 1 10 -10"></path></g><path d="M 296.0 31 h 20 m -10 -10 v 20 m 10 -20 v 20"></path></g></svg></div>
<div><svg class="railroad-diagram" height="62" viewBox="0 0 286.0 62" width="286.0" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
<g transform="translate(.5 .5)">
<style>/* <![CDATA[ */
	svg.railroad-diagram {
		background-color:hsl(30,20%,95%);
	}
	svg.railroad-diagram path {
		stroke-width:3;
		stroke:black;
		fill:rgba(0,0,0,0);
	}
	svg.railroad-diagram text {
		font:bold 14px monospace;
		text-anchor:middle;
	}
	svg.railroad-diagram text.label{
		text-anchor:start;
	}
	svg.railroad-diagram text.comment{
		font:italic 12px monospace;
	}
	svg.railroad-diagram rect{
		stroke-width:3;
		stroke:black;
		fill:hsl(120,100%,90%);
	}
	svg.railroad-diagram rect.group-box {
		stroke: gray;
		stroke-dasharray: 10 5;
		fill: none;
	}

/* ]]> */
</style><g>
<path d="M20 21v20m10 -20v20m-10 -10h20"></path></g><path d="M40 31h10"></path><g class="non-terminal ">
<path d="M50 31h0.0"></path><path d="M88.0 31h0.0"></path><text class="comment" x="69.0" y="36">Jump</text></g><path d="M88 31h10"></path><path d="M98 31h10"></path><g class="terminal ">
<path d="M108 31h0.0"></path><path d="M162.0 31h0.0"></path><rect height="22" rx="10" ry="10" width="54.0" x="108.0" y="20"></rect><text x="135.0" y="35">goto</text></g><path d="M162.0 31h10"></path><path d="M172.0 31h10"></path><g class="non-terminal ">
<path d="M182.0 31h0.0"></path><path d="M236.0 31h0.0"></path><rect height="22" width="54.0" x="182.0" y="20"></rect><text x="209.0" y="35">word</text></g><path d="M236.0 31h10"></path><path d="M 246.0 31 h 20 m -10 -10 v 20 m 10 -20 v 20"></path></g></svg></div>
<div><svg class="railroad-diagram" height="62" viewBox="0 0 1045.5 62" width="1045.5" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
<g transform="translate(.5 .5)">
<style>/* <![CDATA[ */
	svg.railroad-diagram {
		background-color:hsl(30,20%,95%);
	}
	svg.railroad-diagram path {
		stroke-width:3;
		stroke:black;
		fill:rgba(0,0,0,0);
	}
	svg.railroad-diagram text {
		font:bold 14px monospace;
		text-anchor:middle;
	}
	svg.railroad-diagram text.label{
		text-anchor:start;
	}
	svg.railroad-diagram text.comment{
		font:italic 12px monospace;
	}
	svg.railroad-diagram rect{
		stroke-width:3;
		stroke:black;
		fill:hsl(120,100%,90%);
	}
	svg.railroad-diagram rect.group-box {
		stroke: gray;
		stroke-dasharray: 10 5;
		fill: none;
	}

/* ]]> */
</style><g>
<path d="M20 21v20m10 -20v20m-10 -10h20"></path></g><path d="M40 31h10"></path><g class="non-terminal ">
<path d="M50 31h0.0"></path><path d="M151.0 31h0.0"></path><text class="comment" x="100.5" y="36">Iterative (i)</text></g><path d="M151 31h10"></path><path d="M161 31h10"></path><g class="terminal ">
<path d="M171 31h0.0"></path><path d="M216.5 31h0.0"></path><rect height="22" rx="10" ry="10" width="45.5" x="171.0" y="20"></rect><text x="193.75" y="35">for</text></g><path d="M216.5 31h10"></path><path d="M226.5 31h10"></path><g class="non-terminal ">
<path d="M236.5 31h0.0"></path><path d="M341.5 31h0.0"></path><rect height="22" width="105.0" x="236.5" y="20"></rect><text x="289.0" y="35">expression</text></g><path d="M341.5 31h10"></path><path d="M351.5 31h10"></path><g class="terminal ">
<path d="M361.5 31h0.0"></path><path d="M415.5 31h0.0"></path><rect height="22" rx="10" ry="10" width="54.0" x="361.5" y="20"></rect><text x="388.5" y="35">step</text></g><path d="M415.5 31h10"></path><path d="M425.5 31h10"></path><g class="non-terminal ">
<path d="M435.5 31h0.0"></path><path d="M540.5 31h0.0"></path><rect height="22" width="105.0" x="435.5" y="20"></rect><text x="488.0" y="35">expression</text></g><path d="M540.5 31h10"></path><path d="M550.5 31h10"></path><g class="terminal ">
<path d="M560.5 31h0.0"></path><path d="M614.5 31h0.0"></path><rect height="22" rx="10" ry="10" width="54.0" x="560.5" y="20"></rect><text x="587.5" y="35">till</text></g><path d="M614.5 31h10"></path><path d="M624.5 31h10"></path><g class="non-terminal ">
<path d="M634.5 31h0.0"></path><path d="M739.5 31h0.0"></path><rect height="22" width="105.0" x="634.5" y="20"></rect><text x="687.0" y="35">expression</text></g><path d="M739.5 31h10"></path><path d="M749.5 31h10"></path><g class="terminal ">
<path d="M759.5 31h0.0"></path><path d="M796.5 31h0.0"></path><rect height="22" rx="10" ry="10" width="37.0" x="759.5" y="20"></rect><text x="778.0" y="35">do</text></g><path d="M796.5 31h10"></path><path d="M806.5 31h10"></path><g class="non-terminal ">
<path d="M816.5 31h0.0"></path><path d="M904.5 31h0.0"></path><rect height="22" width="88.0" x="816.5" y="20"></rect><text x="860.5" y="35">sequence</text></g><path d="M904.5 31h10"></path><path d="M914.5 31h10"></path><g class="terminal ">
<path d="M924.5 31h0.0"></path><path d="M995.5 31h0.0"></path><rect height="22" rx="10" ry="10" width="71.0" x="924.5" y="20"></rect><text x="960.0" y="35">endfor</text></g><path d="M995.5 31h10"></path><path d="M 1005.5 31 h 20 m -10 -10 v 20 m 10 -20 v 20"></path></g></svg></div>
<div><svg class="railroad-diagram" height="62" viewBox="0 0 688.5 62" width="688.5" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
<g transform="translate(.5 .5)">
<style>/* <![CDATA[ */
	svg.railroad-diagram {
		background-color:hsl(30,20%,95%);
	}
	svg.railroad-diagram path {
		stroke-width:3;
		stroke:black;
		fill:rgba(0,0,0,0);
	}
	svg.railroad-diagram text {
		font:bold 14px monospace;
		text-anchor:middle;
	}
	svg.railroad-diagram text.label{
		text-anchor:start;
	}
	svg.railroad-diagram text.comment{
		font:italic 12px monospace;
	}
	svg.railroad-diagram rect{
		stroke-width:3;
		stroke:black;
		fill:hsl(120,100%,90%);
	}
	svg.railroad-diagram rect.group-box {
		stroke: gray;
		stroke-dasharray: 10 5;
		fill: none;
	}

/* ]]> */
</style><g>
<path d="M20 21v20m10 -20v20m-10 -10h20"></path></g><path d="M40 31h10"></path><g class="non-terminal ">
<path d="M50 31h0.0"></path><path d="M158.0 31h0.0"></path><text class="comment" x="104.0" y="36">Iterative (ii)</text></g><path d="M158 31h10"></path><path d="M168 31h10"></path><g class="terminal ">
<path d="M178 31h0.0"></path><path d="M240.5 31h0.0"></path><rect height="22" rx="10" ry="10" width="62.5" x="178.0" y="20"></rect><text x="209.25" y="35">while</text></g><path d="M240.5 31h10"></path><path d="M250.5 31h10"></path><g class="non-terminal ">
<path d="M260.5 31h0.0"></path><path d="M365.5 31h0.0"></path><rect height="22" width="105.0" x="260.5" y="20"></rect><text x="313.0" y="35">expression</text></g><path d="M365.5 31h10"></path><path d="M375.5 31h10"></path><g class="terminal ">
<path d="M385.5 31h0.0"></path><path d="M422.5 31h0.0"></path><rect height="22" rx="10" ry="10" width="37.0" x="385.5" y="20"></rect><text x="404.0" y="35">do</text></g><path d="M422.5 31h10"></path><path d="M432.5 31h10"></path><g class="non-terminal ">
<path d="M442.5 31h0.0"></path><path d="M530.5 31h0.0"></path><rect height="22" width="88.0" x="442.5" y="20"></rect><text x="486.5" y="35">sequence</text></g><path d="M530.5 31h10"></path><path d="M540.5 31h10"></path><g class="terminal ">
<path d="M550.5 31h0.0"></path><path d="M638.5 31h0.0"></path><rect height="22" rx="10" ry="10" width="88.0" x="550.5" y="20"></rect><text x="594.5" y="35">endwhile</text></g><path d="M638.5 31h10"></path><path d="M 648.5 31 h 20 m -10 -10 v 20 m 10 -20 v 20"></path></g></svg></div>
<div><svg class="railroad-diagram" height="62" viewBox="0 0 695.5 62" width="695.5" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
<g transform="translate(.5 .5)">
<style>/* <![CDATA[ */
	svg.railroad-diagram {
		background-color:hsl(30,20%,95%);
	}
	svg.railroad-diagram path {
		stroke-width:3;
		stroke:black;
		fill:rgba(0,0,0,0);
	}
	svg.railroad-diagram text {
		font:bold 14px monospace;
		text-anchor:middle;
	}
	svg.railroad-diagram text.label{
		text-anchor:start;
	}
	svg.railroad-diagram text.comment{
		font:italic 12px monospace;
	}
	svg.railroad-diagram rect{
		stroke-width:3;
		stroke:black;
		fill:hsl(120,100%,90%);
	}
	svg.railroad-diagram rect.group-box {
		stroke: gray;
		stroke-dasharray: 10 5;
		fill: none;
	}

/* ]]> */
</style><g>
<path d="M20 21v20m10 -20v20m-10 -10h20"></path></g><path d="M40 31h10"></path><g class="non-terminal ">
<path d="M50 31h0.0"></path><path d="M165.0 31h0.0"></path><text class="comment" x="107.5" y="36">Iterative (iii)</text></g><path d="M165 31h10"></path><path d="M175 31h10"></path><g class="terminal ">
<path d="M185 31h0.0"></path><path d="M247.5 31h0.0"></path><rect height="22" rx="10" ry="10" width="62.5" x="185.0" y="20"></rect><text x="216.25" y="35">until</text></g><path d="M247.5 31h10"></path><path d="M257.5 31h10"></path><g class="non-terminal ">
<path d="M267.5 31h0.0"></path><path d="M372.5 31h0.0"></path><rect height="22" width="105.0" x="267.5" y="20"></rect><text x="320.0" y="35">expression</text></g><path d="M372.5 31h10"></path><path d="M382.5 31h10"></path><g class="terminal ">
<path d="M392.5 31h0.0"></path><path d="M429.5 31h0.0"></path><rect height="22" rx="10" ry="10" width="37.0" x="392.5" y="20"></rect><text x="411.0" y="35">do</text></g><path d="M429.5 31h10"></path><path d="M439.5 31h10"></path><g class="non-terminal ">
<path d="M449.5 31h0.0"></path><path d="M537.5 31h0.0"></path><rect height="22" width="88.0" x="449.5" y="20"></rect><text x="493.5" y="35">sequence</text></g><path d="M537.5 31h10"></path><path d="M547.5 31h10"></path><g class="terminal ">
<path d="M557.5 31h0.0"></path><path d="M645.5 31h0.0"></path><rect height="22" rx="10" ry="10" width="88.0" x="557.5" y="20"></rect><text x="601.5" y="35">enduntil</text></g><path d="M645.5 31h10"></path><path d="M 655.5 31 h 20 m -10 -10 v 20 m 10 -20 v 20"></path></g></svg></div>
<div><svg class="railroad-diagram" height="162" viewBox="0 0 1365.5 162" width="1365.5" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
<g transform="translate(.5 .5)">
<style>/* <![CDATA[ */
	svg.railroad-diagram {
		background-color:hsl(30,20%,95%);
	}
	svg.railroad-diagram path {
		stroke-width:3;
		stroke:black;
		fill:rgba(0,0,0,0);
	}
	svg.railroad-diagram text {
		font:bold 14px monospace;
		text-anchor:middle;
	}
	svg.railroad-diagram text.label{
		text-anchor:start;
	}
	svg.railroad-diagram text.comment{
		font:italic 12px monospace;
	}
	svg.railroad-diagram rect{
		stroke-width:3;
		stroke:black;
		fill:hsl(120,100%,90%);
	}
	svg.railroad-diagram rect.group-box {
		stroke: gray;
		stroke-dasharray: 10 5;
		fill: none;
	}

/* ]]> */
</style><g>
<path d="M20 21v20m10 -20v20m-10 -10h20"></path></g><path d="M40 31h10"></path><g class="non-terminal ">
<path d="M50 31h0.0"></path><path d="M158.0 31h0.0"></path><text class="comment" x="104.0" y="36">Iterative (iv)</text></g><path d="M158 31h10"></path><path d="M168 31h10"></path><g class="terminal ">
<path d="M178 31h0.0"></path><path d="M223.5 31h0.0"></path><rect height="22" rx="10" ry="10" width="45.5" x="178.0" y="20"></rect><text x="200.75" y="35">for</text></g><path d="M223.5 31h10"></path><path d="M233.5 31h10"></path><g class="non-terminal ">
<path d="M243.5 31h0.0"></path><path d="M331.5 31h0.0"></path><rect height="22" width="88.0" x="243.5" y="20"></rect><text x="287.5" y="35">variable</text></g><path d="M331.5 31h10"></path><g>
<path d="M341.5 31h0.0"></path><path d="M944.5 31h0.0"></path><path d="M341.5 31h20"></path><g>
<path d="M361.5 31h243.0"></path><path d="M681.5 31h243.0"></path><path d="M604.5 31h20"></path><g class="terminal ">
<path d="M624.5 31h0.0"></path><path d="M661.5 31h0.0"></path><rect height="22" rx="10" ry="10" width="37.0" x="624.5" y="20"></rect><text x="643.0" y="35">in</text></g><path d="M661.5 31h20"></path><path d="M604.5 31a10 10 0 0 1 10 10v10a10 10 0 0 0 10 10"></path><g class="terminal ">
<path d="M624.5 61h0.0"></path><path d="M661.5 61h0.0"></path><rect height="22" rx="10" ry="10" width="37.0" x="624.5" y="50"></rect><text x="643.0" y="65">on</text></g><path d="M661.5 61a10 10 0 0 0 10 -10v-10a10 10 0 0 1 10 -10"></path></g><path d="M924.5 31h20"></path><path d="M341.5 31a10 10 0 0 1 10 10v40a10 10 0 0 0 10 10"></path><g>
<path d="M361.5 91h0.0"></path><path d="M924.5 91h0.0"></path><g>
<path d="M361.5 91h0.0"></path><path d="M877.5 91h0.0"></path><path d="M361.5 91h20"></path><g>
<path d="M381.5 91h476.0"></path></g><path d="M857.5 91h20"></path><path d="M361.5 91a10 10 0 0 1 10 10v0a10 10 0 0 0 10 10"></path><g>
<path d="M381.5 111h0.0"></path><path d="M857.5 111h0.0"></path><g class="terminal ">
<path d="M381.5 111h0.0"></path><path d="M435.5 111h0.0"></path><rect height="22" rx="10" ry="10" width="54.0" x="381.5" y="100"></rect><text x="408.5" y="115">from</text></g><path d="M435.5 111h10"></path><path d="M445.5 111h10"></path><g class="non-terminal ">
<path d="M455.5 111h0.0"></path><path d="M560.5 111h0.0"></path><rect height="22" width="105.0" x="455.5" y="100"></rect><text x="508.0" y="115">expression</text></g><path d="M560.5 111h10"></path><g>
<path d="M570.5 111h0.0"></path><path d="M857.5 111h0.0"></path><path d="M570.5 111h20"></path><g>
<path d="M590.5 111h247.0"></path></g><path d="M837.5 111h20"></path><path d="M570.5 111a10 10 0 0 1 10 10v0a10 10 0 0 0 10 10"></path><g>
<path d="M590.5 131h0.0"></path><path d="M837.5 131h0.0"></path><g class="terminal ">
<path d="M590.5 131h0.0"></path><path d="M627.5 131h0.0"></path><rect height="22" rx="10" ry="10" width="37.0" x="590.5" y="120"></rect><text x="609.0" y="135">by</text></g><path d="M627.5 131h10"></path><path d="M637.5 131h10"></path><g class="non-terminal ">
<path d="M647.5 131h0.0"></path><path d="M837.5 131h0.0"></path><rect height="22" width="190.0" x="647.5" y="120"></rect><text x="742.5" y="135">non empty expression</text></g></g><path d="M837.5 131a10 10 0 0 0 10 -10v0a10 10 0 0 1 10 -10"></path></g></g><path d="M857.5 111a10 10 0 0 0 10 -10v0a10 10 0 0 1 10 -10"></path></g><path d="M877.5 91h10"></path><g class="terminal ">
<path d="M887.5 91h0.0"></path><path d="M924.5 91h0.0"></path><rect height="22" rx="10" ry="10" width="37.0" x="887.5" y="80"></rect><text x="906.0" y="95">to</text></g></g><path d="M924.5 91a10 10 0 0 0 10 -10v-40a10 10 0 0 1 10 -10"></path></g><path d="M944.5 31h10"></path><g class="non-terminal ">
<path d="M954.5 31h0.0"></path><path d="M1059.5 31h0.0"></path><rect height="22" width="105.0" x="954.5" y="20"></rect><text x="1007.0" y="35">expression</text></g><path d="M1059.5 31h10"></path><path d="M1069.5 31h10"></path><g class="terminal ">
<path d="M1079.5 31h0.0"></path><path d="M1116.5 31h0.0"></path><rect height="22" rx="10" ry="10" width="37.0" x="1079.5" y="20"></rect><text x="1098.0" y="35">do</text></g><path d="M1116.5 31h10"></path><path d="M1126.5 31h10"></path><g class="non-terminal ">
<path d="M1136.5 31h0.0"></path><path d="M1224.5 31h0.0"></path><rect height="22" width="88.0" x="1136.5" y="20"></rect><text x="1180.5" y="35">sequence</text></g><path d="M1224.5 31h10"></path><path d="M1234.5 31h10"></path><g class="terminal ">
<path d="M1244.5 31h0.0"></path><path d="M1315.5 31h0.0"></path><rect height="22" rx="10" ry="10" width="71.0" x="1244.5" y="20"></rect><text x="1280.0" y="35">endfor</text></g><path d="M1315.5 31h10"></path><path d="M 1325.5 31 h 20 m -10 -10 v 20 m 10 -20 v 20"></path></g></svg></div>
<div><svg class="railroad-diagram" height="62" viewBox="0 0 906.0 62" width="906.0" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
<g transform="translate(.5 .5)">
<style>/* <![CDATA[ */
	svg.railroad-diagram {
		background-color:hsl(30,20%,95%);
	}
	svg.railroad-diagram path {
		stroke-width:3;
		stroke:black;
		fill:rgba(0,0,0,0);
	}
	svg.railroad-diagram text {
		font:bold 14px monospace;
		text-anchor:middle;
	}
	svg.railroad-diagram text.label{
		text-anchor:start;
	}
	svg.railroad-diagram text.comment{
		font:italic 12px monospace;
	}
	svg.railroad-diagram rect{
		stroke-width:3;
		stroke:black;
		fill:hsl(120,100%,90%);
	}
	svg.railroad-diagram rect.group-box {
		stroke: gray;
		stroke-dasharray: 10 5;
		fill: none;
	}

/* ]]> */
</style><g>
<path d="M20 21v20m10 -20v20m-10 -10h20"></path></g><path d="M40 31h10"></path><g class="non-terminal ">
<path d="M50 31h0.0"></path><path d="M151.0 31h0.0"></path><text class="comment" x="100.5" y="36">Iterative (v)</text></g><path d="M151 31h10"></path><path d="M161 31h10"></path><g class="terminal ">
<path d="M171 31h0.0"></path><path d="M216.5 31h0.0"></path><rect height="22" rx="10" ry="10" width="45.5" x="171.0" y="20"></rect><text x="193.75" y="35">for</text></g><path d="M216.5 31h10"></path><path d="M226.5 31h10"></path><g class="non-terminal ">
<path d="M236.5 31h0.0"></path><path d="M324.5 31h0.0"></path><rect height="22" width="88.0" x="236.5" y="20"></rect><text x="280.5" y="35">variable</text></g><path d="M324.5 31h10"></path><path d="M334.5 31h10"></path><g class="terminal ">
<path d="M344.5 31h0.0"></path><path d="M475.0 31h0.0"></path><rect height="22" rx="10" ry="10" width="130.5" x="344.5" y="20"></rect><text x="409.75" y="35">from&#95;repeater</text></g><path d="M475.0 31h10"></path><path d="M485.0 31h10"></path><g class="non-terminal ">
<path d="M495.0 31h0.0"></path><path d="M600.0 31h0.0"></path><rect height="22" width="105.0" x="495.0" y="20"></rect><text x="547.5" y="35">expression</text></g><path d="M600.0 31h10"></path><path d="M610.0 31h10"></path><g class="terminal ">
<path d="M620.0 31h0.0"></path><path d="M657.0 31h0.0"></path><rect height="22" rx="10" ry="10" width="37.0" x="620.0" y="20"></rect><text x="638.5" y="35">do</text></g><path d="M657.0 31h10"></path><path d="M667.0 31h10"></path><g class="non-terminal ">
<path d="M677.0 31h0.0"></path><path d="M765.0 31h0.0"></path><rect height="22" width="88.0" x="677.0" y="20"></rect><text x="721.0" y="35">sequence</text></g><path d="M765.0 31h10"></path><path d="M775.0 31h10"></path><g class="terminal ">
<path d="M785.0 31h0.0"></path><path d="M856.0 31h0.0"></path><rect height="22" rx="10" ry="10" width="71.0" x="785.0" y="20"></rect><text x="820.5" y="35">endfor</text></g><path d="M856.0 31h10"></path><path d="M 866.0 31 h 20 m -10 -10 v 20 m 10 -20 v 20"></path></g></svg></div>
<div><svg class="railroad-diagram" height="71" viewBox="0 0 899.0 71" width="899.0" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
<g transform="translate(.5 .5)">
<style>/* <![CDATA[ */
	svg.railroad-diagram {
		background-color:hsl(30,20%,95%);
	}
	svg.railroad-diagram path {
		stroke-width:3;
		stroke:black;
		fill:rgba(0,0,0,0);
	}
	svg.railroad-diagram text {
		font:bold 14px monospace;
		text-anchor:middle;
	}
	svg.railroad-diagram text.label{
		text-anchor:start;
	}
	svg.railroad-diagram text.comment{
		font:italic 12px monospace;
	}
	svg.railroad-diagram rect{
		stroke-width:3;
		stroke:black;
		fill:hsl(120,100%,90%);
	}
	svg.railroad-diagram rect.group-box {
		stroke: gray;
		stroke-dasharray: 10 5;
		fill: none;
	}

/* ]]> */
</style><g>
<path d="M20 30v20m10 -20v20m-10 -10h20"></path></g><path d="M40 40h10"></path><g class="non-terminal ">
<path d="M50 40h0.0"></path><path d="M158.0 40h0.0"></path><text class="comment" x="104.0" y="45">Iterative (vi)</text></g><path d="M158 40h10"></path><path d="M168 40h10"></path><g class="terminal ">
<path d="M178 40h0.0"></path><path d="M257.5 40h0.0"></path><rect height="22" rx="10" ry="10" width="79.5" x="178.0" y="29"></rect><text x="217.75" y="44">foreach</text></g><path d="M257.5 40h10"></path><path d="M267.5 40h10"></path><g class="non-terminal ">
<path d="M277.5 40h0.0"></path><path d="M357.0 40h0.0"></path><rect height="22" width="79.5" x="277.5" y="29"></rect><text x="317.25" y="44">pattern</text></g><path d="M357.0 40h10"></path><g>
<path d="M367.0 40h0.0"></path><path d="M569.0 40h0.0"></path><path d="M367.0 40a10 10 0 0 0 10 -10v0a10 10 0 0 1 10 -10"></path><g>
<path d="M387.0 20h162.0"></path></g><path d="M549.0 20a10 10 0 0 1 10 10v0a10 10 0 0 0 10 10"></path><path d="M367.0 40h20"></path><g>
<path d="M387.0 40h0.0"></path><path d="M549.0 40h0.0"></path><g class="terminal ">
<path d="M387.0 40h0.0"></path><path d="M424.0 40h0.0"></path><rect height="22" rx="10" ry="10" width="37.0" x="387.0" y="29"></rect><text x="405.5" y="44">in</text></g><path d="M424.0 40h10"></path><path d="M434.0 40h10"></path><g class="non-terminal ">
<path d="M444.0 40h0.0"></path><path d="M549.0 40h0.0"></path><rect height="22" width="105.0" x="444.0" y="29"></rect><text x="496.5" y="44">expression</text></g></g><path d="M549.0 40h20"></path></g><path d="M569.0 40h10"></path><g class="terminal ">
<path d="M579.0 40h0.0"></path><path d="M616.0 40h0.0"></path><rect height="22" rx="10" ry="10" width="37.0" x="579.0" y="29"></rect><text x="597.5" y="44">do</text></g><path d="M616.0 40h10"></path><path d="M626.0 40h10"></path><g class="non-terminal ">
<path d="M636.0 40h0.0"></path><path d="M724.0 40h0.0"></path><rect height="22" width="88.0" x="636.0" y="29"></rect><text x="680.0" y="44">sequence</text></g><path d="M724.0 40h10"></path><path d="M734.0 40h10"></path><g class="terminal ">
<path d="M744.0 40h0.0"></path><path d="M849.0 40h0.0"></path><rect height="22" rx="10" ry="10" width="105.0" x="744.0" y="29"></rect><text x="796.5" y="44">endforeach</text></g><path d="M849.0 40h10"></path><path d="M 859.0 40 h 20 m -10 -10 v 20 m 10 -20 v 20"></path></g></svg></div>
<div><svg class="railroad-diagram" height="71" viewBox="0 0 1008.0 71" width="1008.0" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
<g transform="translate(.5 .5)">
<style>/* <![CDATA[ */
	svg.railroad-diagram {
		background-color:hsl(30,20%,95%);
	}
	svg.railroad-diagram path {
		stroke-width:3;
		stroke:black;
		fill:rgba(0,0,0,0);
	}
	svg.railroad-diagram text {
		font:bold 14px monospace;
		text-anchor:middle;
	}
	svg.railroad-diagram text.label{
		text-anchor:start;
	}
	svg.railroad-diagram text.comment{
		font:italic 12px monospace;
	}
	svg.railroad-diagram rect{
		stroke-width:3;
		stroke:black;
		fill:hsl(120,100%,90%);
	}
	svg.railroad-diagram rect.group-box {
		stroke: gray;
		stroke-dasharray: 10 5;
		fill: none;
	}

/* ]]> */
</style><g>
<path d="M20 30v20m10 -20v20m-10 -10h20"></path></g><path d="M40 40h10"></path><g class="non-terminal ">
<path d="M50 40h0.0"></path><path d="M165.0 40h0.0"></path><text class="comment" x="107.5" y="45">Iterative (vii)</text></g><path d="M165 40h10"></path><path d="M175 40h10"></path><g class="terminal ">
<path d="M185 40h0.0"></path><path d="M273.0 40h0.0"></path><rect height="22" rx="10" ry="10" width="88.0" x="185.0" y="29"></rect><text x="229.0" y="44">forevery</text></g><path d="M273.0 40h10"></path><path d="M283.0 40h10"></path><g class="non-terminal ">
<path d="M293.0 40h0.0"></path><path d="M457.5 40h0.0"></path><rect height="22" width="164.5" x="293.0" y="29"></rect><text x="375.25" y="44">pattern construct</text></g><path d="M457.5 40h10"></path><g>
<path d="M467.5 40h0.0"></path><path d="M669.5 40h0.0"></path><path d="M467.5 40a10 10 0 0 0 10 -10v0a10 10 0 0 1 10 -10"></path><g>
<path d="M487.5 20h162.0"></path></g><path d="M649.5 20a10 10 0 0 1 10 10v0a10 10 0 0 0 10 10"></path><path d="M467.5 40h20"></path><g>
<path d="M487.5 40h0.0"></path><path d="M649.5 40h0.0"></path><g class="terminal ">
<path d="M487.5 40h0.0"></path><path d="M524.5 40h0.0"></path><rect height="22" rx="10" ry="10" width="37.0" x="487.5" y="29"></rect><text x="506.0" y="44">in</text></g><path d="M524.5 40h10"></path><path d="M534.5 40h10"></path><g class="non-terminal ">
<path d="M544.5 40h0.0"></path><path d="M649.5 40h0.0"></path><rect height="22" width="105.0" x="544.5" y="29"></rect><text x="597.0" y="44">expression</text></g></g><path d="M649.5 40h20"></path></g><path d="M669.5 40h10"></path><g class="terminal ">
<path d="M679.5 40h0.0"></path><path d="M716.5 40h0.0"></path><rect height="22" rx="10" ry="10" width="37.0" x="679.5" y="29"></rect><text x="698.0" y="44">do</text></g><path d="M716.5 40h10"></path><path d="M726.5 40h10"></path><g class="non-terminal ">
<path d="M736.5 40h0.0"></path><path d="M824.5 40h0.0"></path><rect height="22" width="88.0" x="736.5" y="29"></rect><text x="780.5" y="44">sequence</text></g><path d="M824.5 40h10"></path><path d="M834.5 40h10"></path><g class="terminal ">
<path d="M844.5 40h0.0"></path><path d="M958.0 40h0.0"></path><rect height="22" rx="10" ry="10" width="113.5" x="844.5" y="29"></rect><text x="901.25" y="44">endforevery</text></g><path d="M958.0 40h10"></path><path d="M 968.0 40 h 20 m -10 -10 v 20 m 10 -20 v 20"></path></g></svg></div>
<div><svg class="railroad-diagram" height="112" viewBox="0 0 765.0 112" width="765.0" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
<g transform="translate(.5 .5)">
<style>/* <![CDATA[ */
	svg.railroad-diagram {
		background-color:hsl(30,20%,95%);
	}
	svg.railroad-diagram path {
		stroke-width:3;
		stroke:black;
		fill:rgba(0,0,0,0);
	}
	svg.railroad-diagram text {
		font:bold 14px monospace;
		text-anchor:middle;
	}
	svg.railroad-diagram text.label{
		text-anchor:start;
	}
	svg.railroad-diagram text.comment{
		font:italic 12px monospace;
	}
	svg.railroad-diagram rect{
		stroke-width:3;
		stroke:black;
		fill:hsl(120,100%,90%);
	}
	svg.railroad-diagram rect.group-box {
		stroke: gray;
		stroke-dasharray: 10 5;
		fill: none;
	}

/* ]]> */
</style><g>
<path d="M20 21v20m10 -20v20m-10 -10h20"></path></g><path d="M40 31h10"></path><g class="non-terminal ">
<path d="M50 31h0.0"></path><path d="M172.0 31h0.0"></path><text class="comment" x="111.0" y="36">Iterative (viii)</text></g><path d="M172 31h10"></path><path d="M182 31h10"></path><g class="terminal ">
<path d="M192 31h0.0"></path><path d="M263.0 31h0.0"></path><rect height="22" rx="10" ry="10" width="71.0" x="192.0" y="20"></rect><text x="227.5" y="35">repeat</text></g><path d="M263.0 31h10"></path><g>
<path d="M273.0 31h0.0"></path><path d="M500.5 31h0.0"></path><path d="M273.0 31h20"></path><g>
<path d="M293.0 31h187.5"></path></g><path d="M480.5 31h20"></path><path d="M273.0 31a10 10 0 0 1 10 10v0a10 10 0 0 0 10 10"></path><g>
<path d="M293.0 51h0.0"></path><path d="M480.5 51h0.0"></path><g class="non-terminal ">
<path d="M293.0 51h0.0"></path><path d="M398.0 51h0.0"></path><rect height="22" width="105.0" x="293.0" y="40"></rect><text x="345.5" y="55">expression</text></g><path d="M398.0 51h10"></path><path d="M408.0 51h10"></path><g class="terminal ">
<path d="M418.0 51h0.0"></path><path d="M480.5 51h0.0"></path><rect height="22" rx="10" ry="10" width="62.5" x="418.0" y="40"></rect><text x="449.25" y="55">times</text></g></g><path d="M480.5 51a10 10 0 0 0 10 -10v0a10 10 0 0 1 10 -10"></path><path d="M273.0 31a10 10 0 0 1 10 10v30a10 10 0 0 0 10 10"></path><g class="terminal ">
<path d="M293.0 81h54.0"></path><path d="M426.5 81h54.0"></path><rect height="22" rx="10" ry="10" width="79.5" x="347.0" y="70"></rect><text x="386.75" y="85">forever</text></g><path d="M480.5 81a10 10 0 0 0 10 -10v-30a10 10 0 0 1 10 -10"></path></g><path d="M500.5 31h10"></path><g class="non-terminal ">
<path d="M510.5 31h0.0"></path><path d="M598.5 31h0.0"></path><rect height="22" width="88.0" x="510.5" y="20"></rect><text x="554.5" y="35">sequence</text></g><path d="M598.5 31h10"></path><path d="M608.5 31h10"></path><g class="terminal ">
<path d="M618.5 31h0.0"></path><path d="M715.0 31h0.0"></path><rect height="22" rx="10" ry="10" width="96.5" x="618.5" y="20"></rect><text x="666.75" y="35">endrepeat</text></g><path d="M715.0 31h10"></path><path d="M 725.0 31 h 20 m -10 -10 v 20 m 10 -20 v 20"></path></g></svg></div>
<div><svg class="railroad-diagram" height="122" viewBox="0 0 883.5 122" width="883.5" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
<g transform="translate(.5 .5)">
<style>/* <![CDATA[ */
	svg.railroad-diagram {
		background-color:hsl(30,20%,95%);
	}
	svg.railroad-diagram path {
		stroke-width:3;
		stroke:black;
		fill:rgba(0,0,0,0);
	}
	svg.railroad-diagram text {
		font:bold 14px monospace;
		text-anchor:middle;
	}
	svg.railroad-diagram text.label{
		text-anchor:start;
	}
	svg.railroad-diagram text.comment{
		font:italic 12px monospace;
	}
	svg.railroad-diagram rect{
		stroke-width:3;
		stroke:black;
		fill:hsl(120,100%,90%);
	}
	svg.railroad-diagram rect.group-box {
		stroke: gray;
		stroke-dasharray: 10 5;
		fill: none;
	}

/* ]]> */
</style><g>
<path d="M20 21v20m10 -20v20m-10 -10h20"></path></g><path d="M40 31h10"></path><g class="non-terminal ">
<path d="M50 31h0.0"></path><path d="M165.0 31h0.0"></path><text class="comment" x="107.5" y="36">Conditional (i)</text></g><path d="M165 31h10"></path><path d="M175 31h10"></path><g class="terminal ">
<path d="M185 31h0.0"></path><path d="M222.0 31h0.0"></path><rect height="22" rx="10" ry="10" width="37.0" x="185.0" y="20"></rect><text x="203.5" y="35">if</text></g><path d="M222.0 31h10"></path><path d="M232.0 31h10"></path><g>
<path d="M242.0 31h0.0"></path><path d="M549.0 31h0.0"></path><path d="M242.0 31h10"></path><g>
<path d="M252.0 31h0.0"></path><path d="M539.0 31h0.0"></path><g class="non-terminal ">
<path d="M252.0 31h0.0"></path><path d="M357.0 31h0.0"></path><rect height="22" width="105.0" x="252.0" y="20"></rect><text x="304.5" y="35">expression</text></g><path d="M357.0 31h10"></path><path d="M367.0 31h10"></path><g class="terminal ">
<path d="M377.0 31h0.0"></path><path d="M431.0 31h0.0"></path><rect height="22" rx="10" ry="10" width="54.0" x="377.0" y="20"></rect><text x="404.0" y="35">then</text></g><path d="M431.0 31h10"></path><path d="M441.0 31h10"></path><g class="non-terminal ">
<path d="M451.0 31h0.0"></path><path d="M539.0 31h0.0"></path><rect height="22" width="88.0" x="451.0" y="20"></rect><text x="495.0" y="35">sequence</text></g></g><path d="M539.0 31h10"></path><path d="M252.0 31a10 10 0 0 0 -10 10v10a10 10 0 0 0 10 10"></path><g>
<path d="M252.0 61h71.0"></path><path d="M468.0 61h71.0"></path><path d="M323.0 61h20"></path><g class="terminal ">
<path d="M343.0 61h17.0"></path><path d="M431.0 61h17.0"></path><rect height="22" rx="10" ry="10" width="71.0" x="360.0" y="50"></rect><text x="395.5" y="65">elseif</text></g><path d="M448.0 61h20"></path><path d="M323.0 61a10 10 0 0 1 10 10v10a10 10 0 0 0 10 10"></path><g class="terminal ">
<path d="M343.0 91h0.0"></path><path d="M448.0 91h0.0"></path><rect height="22" rx="10" ry="10" width="105.0" x="343.0" y="80"></rect><text x="395.5" y="95">elseunless</text></g><path d="M448.0 91a10 10 0 0 0 10 -10v-10a10 10 0 0 1 10 -10"></path></g><path d="M539.0 61a10 10 0 0 0 10 -10v-10a10 10 0 0 0 -10 -10"></path></g><path d="M549.0 31h10"></path><g>
<path d="M559.0 31h0.0"></path><path d="M761.0 31h0.0"></path><path d="M559.0 31h20"></path><g>
<path d="M579.0 31h162.0"></path></g><path d="M741.0 31h20"></path><path d="M559.0 31a10 10 0 0 1 10 10v0a10 10 0 0 0 10 10"></path><g>
<path d="M579.0 51h0.0"></path><path d="M741.0 51h0.0"></path><g class="terminal ">
<path d="M579.0 51h0.0"></path><path d="M633.0 51h0.0"></path><rect height="22" rx="10" ry="10" width="54.0" x="579.0" y="40"></rect><text x="606.0" y="55">else</text></g><path d="M633.0 51h10"></path><path d="M643.0 51h10"></path><g class="non-terminal ">
<path d="M653.0 51h0.0"></path><path d="M741.0 51h0.0"></path><rect height="22" width="88.0" x="653.0" y="40"></rect><text x="697.0" y="55">sequence</text></g></g><path d="M741.0 51a10 10 0 0 0 10 -10v0a10 10 0 0 1 10 -10"></path></g><path d="M761.0 31h10"></path><g class="terminal ">
<path d="M771.0 31h0.0"></path><path d="M833.5 31h0.0"></path><rect height="22" rx="10" ry="10" width="62.5" x="771.0" y="20"></rect><text x="802.25" y="35">endif</text></g><path d="M833.5 31h10"></path><path d="M 843.5 31 h 20 m -10 -10 v 20 m 10 -20 v 20"></path></g></svg></div>
<div><svg class="railroad-diagram" height="122" viewBox="0 0 958.5 122" width="958.5" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
<g transform="translate(.5 .5)">
<style>/* <![CDATA[ */
	svg.railroad-diagram {
		background-color:hsl(30,20%,95%);
	}
	svg.railroad-diagram path {
		stroke-width:3;
		stroke:black;
		fill:rgba(0,0,0,0);
	}
	svg.railroad-diagram text {
		font:bold 14px monospace;
		text-anchor:middle;
	}
	svg.railroad-diagram text.label{
		text-anchor:start;
	}
	svg.railroad-diagram text.comment{
		font:italic 12px monospace;
	}
	svg.railroad-diagram rect{
		stroke-width:3;
		stroke:black;
		fill:hsl(120,100%,90%);
	}
	svg.railroad-diagram rect.group-box {
		stroke: gray;
		stroke-dasharray: 10 5;
		fill: none;
	}

/* ]]> */
</style><g>
<path d="M20 21v20m10 -20v20m-10 -10h20"></path></g><path d="M40 31h10"></path><g class="non-terminal ">
<path d="M50 31h0.0"></path><path d="M172.0 31h0.0"></path><text class="comment" x="111.0" y="36">Conditional (ii)</text></g><path d="M172 31h10"></path><path d="M182 31h10"></path><g class="terminal ">
<path d="M192 31h0.0"></path><path d="M263.0 31h0.0"></path><rect height="22" rx="10" ry="10" width="71.0" x="192.0" y="20"></rect><text x="227.5" y="35">unless</text></g><path d="M263.0 31h10"></path><path d="M273.0 31h10"></path><g>
<path d="M283.0 31h0.0"></path><path d="M590.0 31h0.0"></path><path d="M283.0 31h10"></path><g>
<path d="M293.0 31h0.0"></path><path d="M580.0 31h0.0"></path><g class="non-terminal ">
<path d="M293.0 31h0.0"></path><path d="M398.0 31h0.0"></path><rect height="22" width="105.0" x="293.0" y="20"></rect><text x="345.5" y="35">expression</text></g><path d="M398.0 31h10"></path><path d="M408.0 31h10"></path><g class="terminal ">
<path d="M418.0 31h0.0"></path><path d="M472.0 31h0.0"></path><rect height="22" rx="10" ry="10" width="54.0" x="418.0" y="20"></rect><text x="445.0" y="35">then</text></g><path d="M472.0 31h10"></path><path d="M482.0 31h10"></path><g class="non-terminal ">
<path d="M492.0 31h0.0"></path><path d="M580.0 31h0.0"></path><rect height="22" width="88.0" x="492.0" y="20"></rect><text x="536.0" y="35">sequence</text></g></g><path d="M580.0 31h10"></path><path d="M293.0 31a10 10 0 0 0 -10 10v10a10 10 0 0 0 10 10"></path><g>
<path d="M293.0 61h71.0"></path><path d="M509.0 61h71.0"></path><path d="M364.0 61h20"></path><g class="terminal ">
<path d="M384.0 61h17.0"></path><path d="M472.0 61h17.0"></path><rect height="22" rx="10" ry="10" width="71.0" x="401.0" y="50"></rect><text x="436.5" y="65">elseif</text></g><path d="M489.0 61h20"></path><path d="M364.0 61a10 10 0 0 1 10 10v10a10 10 0 0 0 10 10"></path><g class="terminal ">
<path d="M384.0 91h0.0"></path><path d="M489.0 91h0.0"></path><rect height="22" rx="10" ry="10" width="105.0" x="384.0" y="80"></rect><text x="436.5" y="95">elseunless</text></g><path d="M489.0 91a10 10 0 0 0 10 -10v-10a10 10 0 0 1 10 -10"></path></g><path d="M580.0 61a10 10 0 0 0 10 -10v-10a10 10 0 0 0 -10 -10"></path></g><path d="M590.0 31h10"></path><g>
<path d="M600.0 31h0.0"></path><path d="M802.0 31h0.0"></path><path d="M600.0 31h20"></path><g>
<path d="M620.0 31h162.0"></path></g><path d="M782.0 31h20"></path><path d="M600.0 31a10 10 0 0 1 10 10v0a10 10 0 0 0 10 10"></path><g>
<path d="M620.0 51h0.0"></path><path d="M782.0 51h0.0"></path><g class="terminal ">
<path d="M620.0 51h0.0"></path><path d="M674.0 51h0.0"></path><rect height="22" rx="10" ry="10" width="54.0" x="620.0" y="40"></rect><text x="647.0" y="55">else</text></g><path d="M674.0 51h10"></path><path d="M684.0 51h10"></path><g class="non-terminal ">
<path d="M694.0 51h0.0"></path><path d="M782.0 51h0.0"></path><rect height="22" width="88.0" x="694.0" y="40"></rect><text x="738.0" y="55">sequence</text></g></g><path d="M782.0 51a10 10 0 0 0 10 -10v0a10 10 0 0 1 10 -10"></path></g><path d="M802.0 31h10"></path><g class="terminal ">
<path d="M812.0 31h0.0"></path><path d="M908.5 31h0.0"></path><rect height="22" rx="10" ry="10" width="96.5" x="812.0" y="20"></rect><text x="860.25" y="35">endunless</text></g><path d="M908.5 31h10"></path><path d="M 918.5 31 h 20 m -10 -10 v 20 m 10 -20 v 20"></path></g></svg></div>
<div><svg class="railroad-diagram" height="212" viewBox="0 0 793.5 212" width="793.5" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
<g transform="translate(.5 .5)">
<style>/* <![CDATA[ */
	svg.railroad-diagram {
		background-color:hsl(30,20%,95%);
	}
	svg.railroad-diagram path {
		stroke-width:3;
		stroke:black;
		fill:rgba(0,0,0,0);
	}
	svg.railroad-diagram text {
		font:bold 14px monospace;
		text-anchor:middle;
	}
	svg.railroad-diagram text.label{
		text-anchor:start;
	}
	svg.railroad-diagram text.comment{
		font:italic 12px monospace;
	}
	svg.railroad-diagram rect{
		stroke-width:3;
		stroke:black;
		fill:hsl(120,100%,90%);
	}
	svg.railroad-diagram rect.group-box {
		stroke: gray;
		stroke-dasharray: 10 5;
		fill: none;
	}

/* ]]> */
</style><g>
<path d="M20 21v20m10 -20v20m-10 -10h20"></path></g><path d="M40 31h10"></path><g class="non-terminal ">
<path d="M50 31h0.0"></path><path d="M130.0 31h0.0"></path><text class="comment" x="90.0" y="36">Loop exits</text></g><path d="M130 31h10"></path><g>
<path d="M140 31h0.0"></path><path d="M537.0 31h0.0"></path><path d="M140.0 31h20"></path><g>
<path d="M160.0 31h114.5"></path><path d="M402.5 31h114.5"></path><path d="M274.5 31h20"></path><g class="terminal ">
<path d="M294.5 31h0.0"></path><path d="M382.5 31h0.0"></path><rect height="22" rx="10" ry="10" width="88.0" x="294.5" y="20"></rect><text x="338.5" y="35">quitloop</text></g><path d="M382.5 31h20"></path><path d="M274.5 31a10 10 0 0 1 10 10v10a10 10 0 0 0 10 10"></path><g class="terminal ">
<path d="M294.5 61h0.0"></path><path d="M382.5 61h0.0"></path><rect height="22" rx="10" ry="10" width="88.0" x="294.5" y="50"></rect><text x="338.5" y="65">nextloop</text></g><path d="M382.5 61a10 10 0 0 0 10 -10v-10a10 10 0 0 1 10 -10"></path></g><path d="M517.0 31h20"></path><path d="M140.0 31a10 10 0 0 1 10 10v40a10 10 0 0 0 10 10"></path><g>
<path d="M160.0 91h0.0"></path><path d="M517.0 91h0.0"></path><g>
<path d="M160.0 91h0.0"></path><path d="M305.0 91h0.0"></path><path d="M160.0 91h20"></path><g class="terminal ">
<path d="M180.0 91h17.0"></path><path d="M268.0 91h17.0"></path><rect height="22" rx="10" ry="10" width="71.0" x="197.0" y="80"></rect><text x="232.5" y="95">quitif</text></g><path d="M285.0 91h20"></path><path d="M160.0 91a10 10 0 0 1 10 10v10a10 10 0 0 0 10 10"></path><g class="terminal ">
<path d="M180.0 121h0.0"></path><path d="M285.0 121h0.0"></path><rect height="22" rx="10" ry="10" width="105.0" x="180.0" y="110"></rect><text x="232.5" y="125">quitunless</text></g><path d="M285.0 121a10 10 0 0 0 10 -10v-10a10 10 0 0 1 10 -10"></path><path d="M160.0 91a10 10 0 0 1 10 10v40a10 10 0 0 0 10 10"></path><g class="terminal ">
<path d="M180.0 151h17.0"></path><path d="M268.0 151h17.0"></path><rect height="22" rx="10" ry="10" width="71.0" x="197.0" y="140"></rect><text x="232.5" y="155">nextif</text></g><path d="M285.0 151a10 10 0 0 0 10 -10v-40a10 10 0 0 1 10 -10"></path><path d="M160.0 91a10 10 0 0 1 10 10v70a10 10 0 0 0 10 10"></path><g class="terminal ">
<path d="M180.0 181h0.0"></path><path d="M285.0 181h0.0"></path><rect height="22" rx="10" ry="10" width="105.0" x="180.0" y="170"></rect><text x="232.5" y="185">nextunless</text></g><path d="M285.0 181a10 10 0 0 0 10 -10v-70a10 10 0 0 1 10 -10"></path></g><path d="M305.0 91h10"></path><g class="terminal ">
<path d="M315.0 91h0.0"></path><path d="M343.5 91h0.0"></path><rect height="22" rx="10" ry="10" width="28.5" x="315.0" y="80"></rect><text x="329.25" y="95">(</text></g><path d="M343.5 91h10"></path><path d="M353.5 91h10"></path><g class="non-terminal ">
<path d="M363.5 91h0.0"></path><path d="M468.5 91h0.0"></path><rect height="22" width="105.0" x="363.5" y="80"></rect><text x="416.0" y="95">expression</text></g><path d="M468.5 91h10"></path><path d="M478.5 91h10"></path><g class="terminal ">
<path d="M488.5 91h0.0"></path><path d="M517.0 91h0.0"></path><rect height="22" rx="10" ry="10" width="28.5" x="488.5" y="80"></rect><text x="502.75" y="95">)</text></g></g><path d="M517.0 91a10 10 0 0 0 10 -10v-40a10 10 0 0 1 10 -10"></path></g><g>
<path d="M537.0 31h0.0"></path><path d="M753.5 31h0.0"></path><path d="M537.0 31h20"></path><g>
<path d="M557.0 31h176.5"></path></g><path d="M733.5 31h20"></path><path d="M537.0 31a10 10 0 0 1 10 10v0a10 10 0 0 0 10 10"></path><g>
<path d="M557.0 51h0.0"></path><path d="M733.5 51h0.0"></path><g class="terminal ">
<path d="M557.0 51h0.0"></path><path d="M585.5 51h0.0"></path><rect height="22" rx="10" ry="10" width="28.5" x="557.0" y="40"></rect><text x="571.25" y="55">(</text></g><path d="M585.5 51h10"></path><path d="M595.5 51h10"></path><g class="non-terminal ">
<path d="M605.5 51h0.0"></path><path d="M685.0 51h0.0"></path><rect height="22" width="79.5" x="605.5" y="40"></rect><text x="645.25" y="55">integer</text></g><path d="M685.0 51h10"></path><path d="M695.0 51h10"></path><g class="terminal ">
<path d="M705.0 51h0.0"></path><path d="M733.5 51h0.0"></path><rect height="22" rx="10" ry="10" width="28.5" x="705.0" y="40"></rect><text x="719.25" y="55">)</text></g></g><path d="M733.5 51a10 10 0 0 0 10 -10v0a10 10 0 0 1 10 -10"></path></g><path d="M 753.5 31 h 20 m -10 -10 v 20 m 10 -20 v 20"></path></g></svg></div>
<div><svg class="railroad-diagram" height="131" viewBox="0 0 868.0 131" width="868.0" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
<g transform="translate(.5 .5)">
<style>/* <![CDATA[ */
	svg.railroad-diagram {
		background-color:hsl(30,20%,95%);
	}
	svg.railroad-diagram path {
		stroke-width:3;
		stroke:black;
		fill:rgba(0,0,0,0);
	}
	svg.railroad-diagram text {
		font:bold 14px monospace;
		text-anchor:middle;
	}
	svg.railroad-diagram text.label{
		text-anchor:start;
	}
	svg.railroad-diagram text.comment{
		font:italic 12px monospace;
	}
	svg.railroad-diagram rect{
		stroke-width:3;
		stroke:black;
		fill:hsl(120,100%,90%);
	}
	svg.railroad-diagram rect.group-box {
		stroke: gray;
		stroke-dasharray: 10 5;
		fill: none;
	}

/* ]]> */
</style><g>
<path d="M20 30v20m10 -20v20m-10 -10h20"></path></g><path d="M40 40h10"></path><g class="non-terminal ">
<path d="M50 40h0.0"></path><path d="M179.0 40h0.0"></path><text class="comment" x="114.5" y="45">Return expression</text></g><path d="M179 40h10"></path><g>
<path d="M189 40h0.0"></path><path d="M603.0 40h0.0"></path><path d="M189.0 40h20"></path><g class="terminal ">
<path d="M209.0 40h151.5"></path><path d="M431.5 40h151.5"></path><rect height="22" rx="10" ry="10" width="71.0" x="360.5" y="29"></rect><text x="396.0" y="44">return</text></g><path d="M583.0 40h20"></path><path d="M189.0 40a10 10 0 0 1 10 10v10a10 10 0 0 0 10 10"></path><g>
<path d="M209.0 70h0.0"></path><path d="M583.0 70h0.0"></path><g>
<path d="M209.0 70h0.0"></path><path d="M371.0 70h0.0"></path><path d="M209.0 70h20"></path><g class="terminal ">
<path d="M229.0 70h17.0"></path><path d="M334.0 70h17.0"></path><rect height="22" rx="10" ry="10" width="88.0" x="246.0" y="59"></rect><text x="290.0" y="74">returnif</text></g><path d="M351.0 70h20"></path><path d="M209.0 70a10 10 0 0 1 10 10v10a10 10 0 0 0 10 10"></path><g class="terminal ">
<path d="M229.0 100h0.0"></path><path d="M351.0 100h0.0"></path><rect height="22" rx="10" ry="10" width="122.0" x="229.0" y="89"></rect><text x="290.0" y="104">returnunless</text></g><path d="M351.0 100a10 10 0 0 0 10 -10v-10a10 10 0 0 1 10 -10"></path></g><path d="M371.0 70h10"></path><g class="terminal ">
<path d="M381.0 70h0.0"></path><path d="M409.5 70h0.0"></path><rect height="22" rx="10" ry="10" width="28.5" x="381.0" y="59"></rect><text x="395.25" y="74">(</text></g><path d="M409.5 70h10"></path><path d="M419.5 70h10"></path><g class="non-terminal ">
<path d="M429.5 70h0.0"></path><path d="M534.5 70h0.0"></path><rect height="22" width="105.0" x="429.5" y="59"></rect><text x="482.0" y="74">expression</text></g><path d="M534.5 70h10"></path><path d="M544.5 70h10"></path><g class="terminal ">
<path d="M554.5 70h0.0"></path><path d="M583.0 70h0.0"></path><rect height="22" rx="10" ry="10" width="28.5" x="554.5" y="59"></rect><text x="568.75" y="74">)</text></g></g><path d="M583.0 70a10 10 0 0 0 10 -10v-10a10 10 0 0 1 10 -10"></path></g><g>
<path d="M603.0 40h0.0"></path><path d="M828.0 40h0.0"></path><path d="M603.0 40a10 10 0 0 0 10 -10v0a10 10 0 0 1 10 -10"></path><g>
<path d="M623.0 20h185.0"></path></g><path d="M808.0 20a10 10 0 0 1 10 10v0a10 10 0 0 0 10 10"></path><path d="M603.0 40h20"></path><g>
<path d="M623.0 40h0.0"></path><path d="M808.0 40h0.0"></path><g class="terminal ">
<path d="M623.0 40h0.0"></path><path d="M651.5 40h0.0"></path><rect height="22" rx="10" ry="10" width="28.5" x="623.0" y="29"></rect><text x="637.25" y="44">(</text></g><path d="M651.5 40h10"></path><path d="M661.5 40h10"></path><g class="non-terminal ">
<path d="M671.5 40h0.0"></path><path d="M759.5 40h0.0"></path><rect height="22" width="88.0" x="671.5" y="29"></rect><text x="715.5" y="44">sequence</text></g><path d="M759.5 40h10"></path><path d="M769.5 40h10"></path><g class="terminal ">
<path d="M779.5 40h0.0"></path><path d="M808.0 40h0.0"></path><rect height="22" rx="10" ry="10" width="28.5" x="779.5" y="29"></rect><text x="793.75" y="44">)</text></g></g><path d="M808.0 40h20"></path></g><path d="M 828.0 40 h 20 m -10 -10 v 20 m 10 -20 v 20"></path></g></svg></div>
<div><svg class="railroad-diagram" height="122" viewBox="0 0 381.0 122" width="381.0" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
<g transform="translate(.5 .5)">
<style>/* <![CDATA[ */
	svg.railroad-diagram {
		background-color:hsl(30,20%,95%);
	}
	svg.railroad-diagram path {
		stroke-width:3;
		stroke:black;
		fill:rgba(0,0,0,0);
	}
	svg.railroad-diagram text {
		font:bold 14px monospace;
		text-anchor:middle;
	}
	svg.railroad-diagram text.label{
		text-anchor:start;
	}
	svg.railroad-diagram text.comment{
		font:italic 12px monospace;
	}
	svg.railroad-diagram rect{
		stroke-width:3;
		stroke:black;
		fill:hsl(120,100%,90%);
	}
	svg.railroad-diagram rect.group-box {
		stroke: gray;
		stroke-dasharray: 10 5;
		fill: none;
	}

/* ]]> */
</style><g>
<path d="M20 21v20m10 -20v20m-10 -10h20"></path></g><path d="M40 31h10"></path><g class="non-terminal ">
<path d="M50 31h0.0"></path><path d="M186.0 31h0.0"></path><text class="comment" x="118.0" y="36">Boolean expression</text></g><path d="M186 31h10"></path><path d="M196 31h10"></path><g>
<path d="M206 31h0.0"></path><path d="M331.0 31h0.0"></path><path d="M206.0 31h10"></path><g class="non-terminal ">
<path d="M216.0 31h0.0"></path><path d="M321.0 31h0.0"></path><rect height="22" width="105.0" x="216.0" y="20"></rect><text x="268.5" y="35">expression</text></g><path d="M321.0 31h10"></path><path d="M216.0 31a10 10 0 0 0 -10 10v10a10 10 0 0 0 10 10"></path><g>
<path d="M216.0 61h9.75"></path><path d="M311.25 61h9.75"></path><path d="M225.75 61h20"></path><g class="terminal ">
<path d="M245.75 61h0.0"></path><path d="M291.25 61h0.0"></path><rect height="22" rx="10" ry="10" width="45.5" x="245.75" y="50"></rect><text x="268.5" y="65">and</text></g><path d="M291.25 61h20"></path><path d="M225.75 61a10 10 0 0 1 10 10v10a10 10 0 0 0 10 10"></path><g class="terminal ">
<path d="M245.75 91h4.25"></path><path d="M287.0 91h4.25"></path><rect height="22" rx="10" ry="10" width="37.0" x="250.0" y="80"></rect><text x="268.5" y="95">or</text></g><path d="M291.25 91a10 10 0 0 0 10 -10v-10a10 10 0 0 1 10 -10"></path></g><path d="M321.0 61a10 10 0 0 0 10 -10v-10a10 10 0 0 0 -10 -10"></path></g><path d="M331.0 31h10"></path><path d="M 341.0 31 h 20 m -10 -10 v 20 m 10 -20 v 20"></path></g></svg></div>
<div><svg class="railroad-diagram" height="62" viewBox="0 0 601.0 62" width="601.0" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
<g transform="translate(.5 .5)">
<style>/* <![CDATA[ */
	svg.railroad-diagram {
		background-color:hsl(30,20%,95%);
	}
	svg.railroad-diagram path {
		stroke-width:3;
		stroke:black;
		fill:rgba(0,0,0,0);
	}
	svg.railroad-diagram text {
		font:bold 14px monospace;
		text-anchor:middle;
	}
	svg.railroad-diagram text.label{
		text-anchor:start;
	}
	svg.railroad-diagram text.comment{
		font:italic 12px monospace;
	}
	svg.railroad-diagram rect{
		stroke-width:3;
		stroke:black;
		fill:hsl(120,100%,90%);
	}
	svg.railroad-diagram rect.group-box {
		stroke: gray;
		stroke-dasharray: 10 5;
		fill: none;
	}

/* ]]> */
</style><g>
<path d="M20 21v20m10 -20v20m-10 -10h20"></path></g><path d="M40 31h10"></path><g class="non-terminal ">
<path d="M50 31h0.0"></path><path d="M193.0 31h0.0"></path><text class="comment" x="121.5" y="36">Operator expression</text></g><path d="M193 31h10"></path><path d="M203 31h10"></path><g class="non-terminal ">
<path d="M213 31h0.0"></path><path d="M318.0 31h0.0"></path><rect height="22" width="105.0" x="213.0" y="20"></rect><text x="265.5" y="35">expression</text></g><path d="M318.0 31h10"></path><path d="M328.0 31h10"></path><g class="non-terminal ">
<path d="M338.0 31h0.0"></path><path d="M426.0 31h0.0"></path><rect height="22" width="88.0" x="338.0" y="20"></rect><text x="382.0" y="35">operator</text></g><path d="M426.0 31h10"></path><path d="M436.0 31h10"></path><g class="non-terminal ">
<path d="M446.0 31h0.0"></path><path d="M551.0 31h0.0"></path><rect height="22" width="105.0" x="446.0" y="20"></rect><text x="498.5" y="35">expression</text></g><path d="M551.0 31h10"></path><path d="M 561.0 31 h 20 m -10 -10 v 20 m 10 -20 v 20"></path></g></svg></div>
<div><svg class="railroad-diagram" height="142" viewBox="0 0 742.0 142" width="742.0" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
<g transform="translate(.5 .5)">
<style>/* <![CDATA[ */
	svg.railroad-diagram {
		background-color:hsl(30,20%,95%);
	}
	svg.railroad-diagram path {
		stroke-width:3;
		stroke:black;
		fill:rgba(0,0,0,0);
	}
	svg.railroad-diagram text {
		font:bold 14px monospace;
		text-anchor:middle;
	}
	svg.railroad-diagram text.label{
		text-anchor:start;
	}
	svg.railroad-diagram text.comment{
		font:italic 12px monospace;
	}
	svg.railroad-diagram rect{
		stroke-width:3;
		stroke:black;
		fill:hsl(120,100%,90%);
	}
	svg.railroad-diagram rect.group-box {
		stroke: gray;
		stroke-dasharray: 10 5;
		fill: none;
	}

/* ]]> */
</style><g>
<path d="M20 21v20m10 -20v20m-10 -10h20"></path></g><path d="M40 31h10"></path><g class="non-terminal ">
<path d="M50 31h0.0"></path><path d="M200.0 31h0.0"></path><text class="comment" x="125.0" y="36">Function application</text></g><path d="M200 31h10"></path><g>
<path d="M210 31h0.0"></path><path d="M702.0 31h0.0"></path><path d="M210.0 31h20"></path><g>
<path d="M230.0 31h0.0"></path><path d="M682.0 31h0.0"></path><g class="non-terminal ">
<path d="M230.0 31h0.0"></path><path d="M420.0 31h0.0"></path><rect height="22" width="190.0" x="230.0" y="20"></rect><text x="325.0" y="35">non empty expression</text></g><path d="M420.0 31h10"></path><path d="M430.0 31h10"></path><g class="terminal ">
<path d="M440.0 31h0.0"></path><path d="M468.5 31h0.0"></path><rect height="22" rx="10" ry="10" width="28.5" x="440.0" y="20"></rect><text x="454.25" y="35">(</text></g><path d="M468.5 31h10"></path><g>
<path d="M478.5 31h0.0"></path><path d="M643.5 31h0.0"></path><path d="M478.5 31h20"></path><g>
<path d="M498.5 31h125.0"></path></g><path d="M623.5 31h20"></path><path d="M478.5 31a10 10 0 0 1 10 10v0a10 10 0 0 0 10 10"></path><g>
<path d="M498.5 51h0.0"></path><path d="M623.5 51h0.0"></path><path d="M498.5 51h10"></path><g class="non-terminal ">
<path d="M508.5 51h0.0"></path><path d="M613.5 51h0.0"></path><rect height="22" width="105.0" x="508.5" y="40"></rect><text x="561.0" y="55">expression</text></g><path d="M613.5 51h10"></path><path d="M508.5 51a10 10 0 0 0 -10 10v10a10 10 0 0 0 10 10"></path><g class="terminal ">
<path d="M508.5 81h38.25"></path><path d="M575.25 81h38.25"></path><rect height="22" rx="10" ry="10" width="28.5" x="546.75" y="70"></rect><text x="561.0" y="85">,</text></g><path d="M613.5 81a10 10 0 0 0 10 -10v-10a10 10 0 0 0 -10 -10"></path></g><path d="M623.5 51a10 10 0 0 0 10 -10v0a10 10 0 0 1 10 -10"></path></g><path d="M643.5 31h10"></path><g class="terminal ">
<path d="M653.5 31h0.0"></path><path d="M682.0 31h0.0"></path><rect height="22" rx="10" ry="10" width="28.5" x="653.5" y="20"></rect><text x="667.75" y="35">)</text></g></g><path d="M682.0 31h20"></path><path d="M210.0 31a10 10 0 0 1 10 10v60a10 10 0 0 0 10 10"></path><g>
<path d="M230.0 111h86.75"></path><path d="M595.25 111h86.75"></path><g class="non-terminal ">
<path d="M316.75 111h0.0"></path><path d="M421.75 111h0.0"></path><rect height="22" width="105.0" x="316.75" y="100"></rect><text x="369.25" y="115">expression</text></g><path d="M421.75 111h10"></path><path d="M431.75 111h10"></path><g class="terminal ">
<path d="M441.75 111h0.0"></path><path d="M470.25 111h0.0"></path><rect height="22" rx="10" ry="10" width="28.5" x="441.75" y="100"></rect><text x="456.0" y="115">.</text></g><path d="M470.25 111h10"></path><path d="M480.25 111h10"></path><g class="non-terminal ">
<path d="M490.25 111h0.0"></path><path d="M595.25 111h0.0"></path><rect height="22" width="105.0" x="490.25" y="100"></rect><text x="542.75" y="115">expression</text></g></g><path d="M682.0 111a10 10 0 0 0 10 -10v-60a10 10 0 0 1 10 -10"></path></g><path d="M 702.0 31 h 20 m -10 -10 v 20 m 10 -20 v 20"></path></g></svg></div>
