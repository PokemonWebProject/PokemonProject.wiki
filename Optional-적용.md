# Board Service 중 mapper.get(..) 에 Optional 적용하면..


```java
    public Board get(int seq){
        Board board = mapper.get(seq);
        addBoardData(board);
        return board;
    }
```

위와 같이 select된 board 데이터에 Optional을 아래와 같이 씌우면

```java
    public Optional<Board> get(int seq){
        Board board = mapper.get(seq);
        addBoardData(board);
        return Optional.ofNullable(board);
    }
```

BoardController에서 boardservice.get(..) 할때 아래와 같이 사용하면 된다

```java
   Board board = boardListService.get(num).orElseThrow(() -> new AlertBackException("게시글을 찾을 수 없습니다.", HttpServletResponse.SC_NOT_FOUND));
```




