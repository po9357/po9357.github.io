---
layout: post
title: <p>[Spring] 스프링 게시판 만들기 - 페이징(Paging) 처리하기</p>
description: >
  글 목록을 보여줄 때 더 깔끔하고 편리하게 보여주기 위한 페이징 처리에 대해 알아본다
image: /assets/img/programming.jpg
tags: [Spring, Spring MVC, JSP]
comments: true
---
<head>
  <link rel="stylesheet" type="text/css" href="../../assets/css/obsidian.css" />
</head>
 
 페이징 처리를 하는 방법은 아주 다양하다. <br>
 본 게시글이 이해가 안가거나 맘에 들지 않는다면 다른 페이징 방법도 많으니 한 번 찾아보는것을 추천한다.

## 페이징(Paging) 처리하기
 
 <img src="/assets/img/spring/pagingVO.png">

 페이징, 업로드 등 다양한 유틸에 관한 코드를 작성할 패키지를 하나 만든다.<br>
 해당 패키지 안에 페이징을 담당할 **PagingVO**를 만들고 아래 코드를 작성한다.

~~~java
public class PagingVO {
	
	// 현재페이지, 시작페이지, 끝페이지, 게시글 총 갯수, 페이지당 글 갯수, 마지막페이지, SQL쿼리에 쓸 start, end
	private int nowPage, startPage, endPage, total, cntPerPage, lastPage, start, end;
	private int cntPage = 5;
	
	public PagingVO() {
	}
	public PagingVO(int total, int nowPage, int cntPerPage) {
		setNowPage(nowPage);
		setCntPerPage(cntPerPage);
		setTotal(total);
		calcLastPage(getTotal(), getCntPerPage());
		calcStartEndPage(getNowPage(), cntPage);
		calcStartEnd(getNowPage(), getCntPerPage());
	}
	// 제일 마지막 페이지 계산
	public void calcLastPage(int total, int cntPerPage) {
		setLastPage((int) Math.ceil((double)total / (double)cntPerPage));
	}
	// 시작, 끝 페이지 계산
	public void calcStartEndPage(int nowPage, int cntPage) {
		setEndPage(((int)Math.ceil((double)nowPage / (double)cntPage)) * cntPage);
		if (getLastPage() < getEndPage()) {
			setEndPage(getLastPage());
		}
		setStartPage(getEndPage() - cntPage + 1);
		if (getStartPage() < 1) {
			setStartPage(1);
		}
	}
	// DB 쿼리에서 사용할 start, end값 계산
	public void calcStartEnd(int nowPage, int cntPerPage) {
		setEnd(nowPage * cntPerPage);
		setStart(getEnd() - cntPerPage + 1);
	}
	
	public int getNowPage() {
		return nowPage;
	}
	public void setNowPage(int nowPage) {
		this.nowPage = nowPage;
	}
	public int getStartPage() {
		return startPage;
	}
	public void setStartPage(int startPage) {
		this.startPage = startPage;
	}
	public int getEndPage() {
		return endPage;
	}
	public void setEndPage(int endPage) {
		this.endPage = endPage;
	}
	public int getTotal() {
		return total;
	}
	public void setTotal(int total) {
		this.total = total;
	}
	public int getCntPerPage() {
		return cntPerPage;
	}
	public void setCntPerPage(int cntPerPage) {
		this.cntPerPage = cntPerPage;
	}
	public int getLastPage() {
		return lastPage;
	}
	public void setLastPage(int lastPage) {
		this.lastPage = lastPage;
	}
	public int getStart() {
		return start;
	}
	public void setStart(int start) {
		this.start = start;
	}
	public int getEnd() {
		return end;
	}
	public void setEnd(int end) {
		this.end = end;
	}	
	public int getCntPage() {
		return cntPage;
	}
	public void setCntPage(int cntPage) {
		this.cntPage = cntPage;
	}
	@Override
	public String toString() {
		return "PagingVO [nowPage=" + nowPage + ", startPage=" + startPage + ", endPage=" + endPage + ", total=" + total
				+ ", cntPerPage=" + cntPerPage + ", lastPage=" + lastPage + ", start=" + start + ", end=" + end
				+ ", cntPage=" + cntPage + "]";
	}
}
~~~
 
 Getter, Setter때문에 코드가 좀 길지만 Get, Set메소드를 제외하면 얼마 되지 않는다.<br>
 페이징 알고리즘은 크게 어렵지 않으니 일단 적용한 후에 천천히 읽어보면 이해될 것이다.

~~~xml
<!-- 총 게시글 갯수 출력 -->
<select id="countBoard" resultType="int">
	SELECT COUNT(*) FROM BOARD
</select>

<!-- 페이징 처리 후 게시글 조회 -->
<select id="selectBoard" resultType="com.my.spring.domain.BoardVO">
	SELECT * 
		FROM (
			SELECT ROWNUM RN, A.* 
				FROM (
						SELECT * 
						FROM BOARD 
						ORDER BY SEQ DESC 
						) A
				)
	WHERE RN BETWEEN #{start} AND #{end}
</select>
~~~

**BoardMapper.xml**에 위 sql문을 작성해준다. <br>
**Rownum**을 이용해 페이징 처리를 진행한다.

> **참고:**
> - **최신순 정렬:** Oracle에서 `ROWNUM`은 `ORDER BY`보다 먼저 번호가 매겨진다. 따라서 위처럼 가장 안쪽 서브쿼리에서 `ORDER BY SEQ DESC`로 먼저 정렬한 뒤 `ROWNUM`을 붙이고, 바깥에서 `BETWEEN`으로 잘라야 전체 글 기준 최신순으로 나온다.
> - **resultType:** `PagingVO`는 `#{start}`, `#{end}` 값을 넘기는 입력 파라미터이고, 조회 결과 한 행을 담는 타입은 **BoardVO**가 맞다.
> - **DAO 파일이 없는 이유:** 본 시리즈에서는 별도의 DAO 클래스를 두지 않고 MyBatis의 **Mapper 인터페이스**(BoardMapper)를 서비스에서 바로 주입받아 사용하는 방식을 쓴다.

~~~java
// 게시물 총 갯수
public int countBoard();

// 페이징 처리 게시글 조회
public List<BoardVO> selectBoard(PagingVO vo);
~~~

**BoardMapper**와 **BoardService**에 위 메소드들을 추가해준다.

~~~java
@Override
public int countBoard() {
	return mapper.countBoard();
}

@Override
public List<BoardVO> selectBoard(PagingVO vo) {
	return mapper.selectBoard(vo);
}
~~~

**BoardServiceImpl**에 위 메소드들을 추가한다.

이번 포스팅에서 다루는 주요 파일 위치는 아래와 같으니 패키지 구성이 헷갈린다면 참고하자.

~~~text
src/main/java/com/my/spring
├── controller/MainController.java
├── domain/BoardVO.java
├── mapper/BoardMapper.java
├── service/
│   ├── BoardService.java
│   └── BoardServiceImpl.java
└── (생성한 유틸 패키지)/PagingVO.java
src/main/resources/mapper/BoardMapper.xml
src/main/webapp/WEB-INF/views/board/boardPaging.jsp
~~~

~~~java
@GetMapping("boardList")
public String boardList(PagingVO vo, Model model
		, @RequestParam(value="nowPage", required=false)String nowPage
		, @RequestParam(value="cntPerPage", required=false)String cntPerPage) {
	
	int total = boardService.countBoard();
	if (nowPage == null && cntPerPage == null) {
		nowPage = "1";
		cntPerPage = "5";
	} else if (nowPage == null) {
		nowPage = "1";
	} else if (cntPerPage == null) { 
		cntPerPage = "5";
	}
	vo = new PagingVO(total, Integer.parseInt(nowPage), Integer.parseInt(cntPerPage));
	model.addAttribute("paging", vo);
	model.addAttribute("viewAll", boardService.selectBoard(vo));
	return "board/boardPaging";
}
~~~

**MainController**에 위 메소드를 작성한 뒤 **views/board** 폴더에 **boardPaging.jsp**파일을 만든다.

~~~html
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %>
<%@ taglib prefix="fmt" uri="http://java.sun.com/jsp/jstl/fmt" %>
<!DOCTYPE html>
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
<title>게시판 목록</title>
</head>
<style>
	h2 {
		text-align: center;
	}
	table {
		width: 100%;
	}
	#outter {
		display: block;
		width: 60%;
		margin: auto;
	}
	a {
		text-decoration: none;
	}
</style>
<script>
	function selChange() {
		var sel = document.getElementById('cntPerPage').value;
		location.href="boardList?nowPage=1&cntPerPage="+sel;
	}
</script>
<body>
<h2>게시판</h2>

<div id="outter">
	<div style="float: right;">
		<select id="cntPerPage" name="sel" onchange="selChange()">
			<option value="5"
				<c:if test="${paging.cntPerPage == 5}">selected</c:if>>5줄 보기</option>
			<option value="10"
				<c:if test="${paging.cntPerPage == 10}">selected</c:if>>10줄 보기</option>
			<option value="15"
				<c:if test="${paging.cntPerPage == 15}">selected</c:if>>15줄 보기</option>
			<option value="20"
				<c:if test="${paging.cntPerPage == 20}">selected</c:if>>20줄 보기</option>
		</select>
	</div> <!-- 옵션선택 끝 -->
	<table border="1">
		<tr>
			<td>No.</td>
			<td width="50%">제목</td>
			<td>작성자</td>
			<td>등록일</td>
			<td>조회수</td>		
		</tr>
		<c:forEach items="${viewAll }" var="list">
			<tr>
				<td>${list.seq }</td>
				<td><a href='detail?seq=${list.seq }'>${list.title }</a></td>
				<td>${list.writer }</td>
				<td><fmt:formatDate value="${list.regdate }" pattern="yyyy.MM.dd"/> </td>
				<td>${list.cnt }</td>
			</tr>
		</c:forEach>
	</table>
	<input type="button" value="글쓰기" style="float: right;" onclick="location.href='/write'"><br>
	
	<div style="display: block; text-align: center;">		
		<c:if test="${paging.startPage != 1 }">
			<a href="/boardList?nowPage=${paging.startPage - 1 }&cntPerPage=${paging.cntPerPage}">&lt;</a>
		</c:if>
		<c:forEach begin="${paging.startPage }" end="${paging.endPage }" var="p">
			<c:choose>
				<c:when test="${p == paging.nowPage }">
					<b>${p }</b>
				</c:when>
				<c:when test="${p != paging.nowPage }">
					<a href="/boardList?nowPage=${p }&cntPerPage=${paging.cntPerPage}">${p }</a>
				</c:when>
			</c:choose>
		</c:forEach>
		<c:if test="${paging.endPage != paging.lastPage}">
			<a href="/boardList?nowPage=${paging.endPage+1 }&cntPerPage=${paging.cntPerPage}">&gt;</a>
		</c:if>
	</div>
</div>
</body>
</html>
~~~

이 전에 작성했던 **boardList.jsp**를 복사해 페이징에 필요한 부분 몇개를 추가한 것이다.<br>
이제 더미데이터를 잔뜩 만들고 프로젝트를 실행해 테스트해본다.<br>

~~~sql
INSERT INTO BOARD SELECT BOARD_SEQ.NEXTVAL, TITLE, WRITER, CONTENT, REGDATE, CNT FROM BOARD;
~~~

이런식으로 더미데이터를 쉽게 불릴 수 있다.

<img src="/assets/img/spring/boardPaging1.png">

서버를 실행시키고 **localhost:포트번호/boardList**로 접속하면 이런 화면이 나온다.

<img src="/assets/img/spring/boardPaging2.png">

페이지를 이동하거나 갯수를 조절해도 이상없이 작동한다면 성공이다.