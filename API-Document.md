
</head>
<body class="article toc2 toc-left">
<div id="header">
<h1>회원 정보 검색</h1>
<div class="details">
<span id="revnumber">version 0.0.1-SNAPSHOT</span>
</div>
<div id="toc" class="toc2">
<div id="toctitle">Table of Contents</div>
<ul class="sectlevel1">
<li><a href="#_membercontroller">1. MemberController</a>
<ul class="sectlevel2">
<li><a href="#_회원_검색">1.1. 회원 검색</a></li>
<li><a href="#_회원_회사_지역별_검색">1.2. 회원 회사 지역별 검색</a></li>
<li><a href="#_회원_회사_업종별_검색">1.3. 회원 회사 업종별 검색</a></li>
</ul>
</li>
</ul>
</div>
</div>
<div id="content">
<div id="preamble">
<div class="sectionbody">
<div class="paragraph">
<p>v1.0.0, 2022.04.08</p>
</div>
<hr>
</div>
</div>
<div class="sect1">
<h2 id="_membercontroller">1. MemberController</h2>
<div class="sectionbody">
<div class="sect2">
<h3 id="_회원_검색">1.1. 회원 검색</h3>
<div class="listingblock">
<div class="title">curl-request</div>
<div class="content">
<pre class="prettyprint highlight"><code data-lang="bash">$ curl 'http://localhost:8080/v1/members' -i -X GET \
    -H 'Accept: application/json'</code></pre>
</div>
</div>
<div class="listingblock">
<div class="title">http-request</div>
<div class="content">
<pre class="prettyprint highlight nowrap"><code data-lang="http">GET /v1/members HTTP/1.1
Accept: application/json
Host: localhost:8080</code></pre>
</div>
</div>
<div class="listingblock">
<div class="title">http-response</div>
<div class="content">
<pre class="prettyprint highlight nowrap"><code data-lang="http">HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 328

[ {
  "memberId" : 1,
  "name" : "김코딩",
  "sex" : "m",
  "company_name" : "프로젝트스테이츠",
  "company_type" : 5,
  "company_location" : 1
}, {
  "memberId" : 2,
  "name" : "김딩코",
  "sex" : "w",
  "company_name" : "프로젝트스테이츠",
  "company_type" : 3,
  "company_location" : 2
} ]</code></pre>
</div>
</div>
<div class="listingblock">
<div class="title">response-body</div>
<div class="content">
<pre class="prettyprint highlight nowrap"><code>[ {
  "memberId" : 1,
  "name" : "김코딩",
  "sex" : "m",
  "company_name" : "프로젝트스테이츠",
  "company_type" : 5,
  "company_location" : 1
}, {
  "memberId" : 2,
  "name" : "김딩코",
  "sex" : "w",
  "company_name" : "프로젝트스테이츠",
  "company_type" : 3,
  "company_location" : 2
} ]</code></pre>
</div>
</div>
<table class="tableblock frame-all grid-all stretch">
<caption class="title">Table 1. response-fields</caption>
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>[]</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Array</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">결과 데이터</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>[].memberId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">회원 식별자</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>[].name</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">회원 이름</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>[].sex</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">회원 성별</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>[].company_name</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">회원 회사</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>[].company_type</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">회원 회사 종류</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>[].company_location</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">회원 회사 지역</p></td>
</tr>
</tbody>
</table>
</div>
<div class="sect2">
<h3 id="_회원_회사_지역별_검색">1.2. 회원 회사 지역별 검색</h3>
<div class="listingblock">
<div class="title">curl-request</div>
<div class="content">
<pre class="prettyprint highlight"><code data-lang="bash">$ curl 'http://localhost:8080/v1/members/location/1' -i -X GET \
    -H 'Accept: application/json'</code></pre>
</div>
</div>
<div class="listingblock">
<div class="title">http-request</div>
<div class="content">
<pre class="prettyprint highlight nowrap"><code data-lang="http">GET /v1/members/location/1 HTTP/1.1
Accept: application/json
Host: localhost:8080</code></pre>
</div>
</div>
<div class="listingblock">
<div class="title">http-response</div>
<div class="content">
<pre class="prettyprint highlight nowrap"><code data-lang="http">HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 328

[ {
  "memberId" : 1,
  "name" : "김코딩",
  "sex" : "m",
  "company_name" : "프로젝트스테이츠",
  "company_type" : 5,
  "company_location" : 1
}, {
  "memberId" : 2,
  "name" : "김딩코",
  "sex" : "w",
  "company_name" : "프로젝트스테이츠",
  "company_type" : 3,
  "company_location" : 1
} ]</code></pre>
</div>
</div>
<table class="tableblock frame-all grid-all stretch">
<caption class="title">Table 2. /v1/members/location/{location}</caption>
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Parameter</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>location</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">회원 회사 지역</p></td>
</tr>
</tbody>
</table>
<div class="listingblock">
<div class="title">response-body</div>
<div class="content">
<pre class="prettyprint highlight nowrap"><code>[ {
  "memberId" : 1,
  "name" : "김코딩",
  "sex" : "m",
  "company_name" : "프로젝트스테이츠",
  "company_type" : 5,
  "company_location" : 1
}, {
  "memberId" : 2,
  "name" : "김딩코",
  "sex" : "w",
  "company_name" : "프로젝트스테이츠",
  "company_type" : 3,
  "company_location" : 1
} ]</code></pre>
</div>
</div>
<table class="tableblock frame-all grid-all stretch">
<caption class="title">Table 3. response-fields</caption>
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>[]</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Array</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">결과 데이터</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>[].memberId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">회원 식별자</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>[].name</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">회원 이름</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>[].sex</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">회원 성별</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>[].company_name</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">회원 회사</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>[].company_type</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">회원 회사 종류</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>[].company_location</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">회원 회사 지역</p></td>
</tr>
</tbody>
</table>
</div>
<div class="sect2">
<h3 id="_회원_회사_업종별_검색">1.3. 회원 회사 업종별 검색</h3>
<div class="listingblock">
<div class="title">curl-request</div>
<div class="content">
<pre class="prettyprint highlight"><code data-lang="bash">$ curl 'http://localhost:8080/v1/members/type/5' -i -X GET \
    -H 'Accept: application/json'</code></pre>
</div>
</div>
<div class="listingblock">
<div class="title">http-request</div>
<div class="content">
<pre class="prettyprint highlight nowrap"><code data-lang="http">GET /v1/members/type/5 HTTP/1.1
Accept: application/json
Host: localhost:8080</code></pre>
</div>
</div>
<div class="listingblock">
<div class="title">http-response</div>
<div class="content">
<pre class="prettyprint highlight nowrap"><code data-lang="http">HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 328

[ {
  "memberId" : 1,
  "name" : "김코딩",
  "sex" : "m",
  "company_name" : "프로젝트스테이츠",
  "company_type" : 5,
  "company_location" : 1
}, {
  "memberId" : 2,
  "name" : "김딩코",
  "sex" : "w",
  "company_name" : "프로젝트스테이츠",
  "company_type" : 5,
  "company_location" : 2
} ]</code></pre>
</div>
</div>
<table class="tableblock frame-all grid-all stretch">
<caption class="title">Table 4. /v1/members/type/{type}</caption>
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Parameter</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>type</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">회원 회사 종류</p></td>
</tr>
</tbody>
</table>
<div class="listingblock">
<div class="title">response-body</div>
<div class="content">
<pre class="prettyprint highlight nowrap"><code>[ {
  "memberId" : 1,
  "name" : "김코딩",
  "sex" : "m",
  "company_name" : "프로젝트스테이츠",
  "company_type" : 5,
  "company_location" : 1
}, {
  "memberId" : 2,
  "name" : "김딩코",
  "sex" : "w",
  "company_name" : "프로젝트스테이츠",
  "company_type" : 5,
  "company_location" : 2
} ]</code></pre>
</div>
</div>
<table class="tableblock frame-all grid-all stretch">
<caption class="title">Table 5. response-fields</caption>
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Path</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>[]</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Array</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">결과 데이터</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>[].memberId</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">회원 식별자</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>[].name</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">회원 이름</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>[].sex</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">회원 성별</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>[].company_name</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>String</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">회원 회사</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>[].company_type</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">회원 회사 종류</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>[].company_location</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><code>Number</code></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">회원 회사 지역</p></td>
</tr>
</tbody>
</table>
</div>
</div>
</div>
</div>
<div id="footer">
<div id="footer-text">
Version 0.0.1-SNAPSHOT<br>
Last updated 2022-08-16 15:41:55 +0900
</div>
</div>
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/prettify/r298/prettify.min.css">
<script src="https://cdnjs.cloudflare.com/ajax/libs/prettify/r298/run_prettify.min.js"></script>
</body>
</html>