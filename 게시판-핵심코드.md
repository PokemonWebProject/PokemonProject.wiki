# 게시판 핵심코드

## 하나의 게시글에 다수개의 첨부파일을 붙이기 

### entities

```java
@Data
public abstract class AbstractBoard {
    private List<FileInfo> editorFiles;
    private List<FileInfo> attachFiles;
} 

@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class Board extends AbstractBoard {
    private long artNo;
    private String artTitle;
    private long userNo;
    private String userName;
    private String artBody;
    private String fileName;
    private long readCnt;
    private LocalDateTime regDt;
    private LocalDateTime modDt;
    private String gid;
}
```
### 파일 업로드 Service에 UUID로 gid 생성하여 insert하기
```java
@Service
@RequiredArgsConstructor
public class FileUploadService {
    private final FileInfoSaveService saveService;
    private final FileInfoService infoService;


    public List<FileInfo> uploads() {
        HttpServletRequest request = BeanContainer.getInstance().getBean(HttpServletRequest.class);

        JakartaServletDiskFileUpload upload = new JakartaServletDiskFileUpload();
        upload.setSizeMax(1024 * 1024 * 30); // 최대 파일 업로드 용량 30MB

        String gid = null, location = null;

        try {
            List<DiskFileItem> items = upload.parseRequest(request);

            // 양식 데이터 분리 
            Map<String, String> formData = new HashMap<>();
            for (DiskFileItem item : items) {
                if (item.isFormField()) { // 일반 양식 데이터
                    String name = item.getFieldName();
                    String value = item.getString(Charset.forName("UTF-8"));
                    formData.put(name, value);
                }
            }

            gid = formData.getOrDefault("gid", UUID.randomUUID().toString());
            location = formData.getOrDefault("location", "");
           

            /* 파일 업로드 처리 */
            for (DiskFileItem item : items) {
                if (item.isFormField()) { // 일반 양식데이터는 건너뛰기
                    continue;
                }

                // 파일 정보 저장  파일명.파일명.확장자
                String fileName = item.getName();
                String extension = fileName.substring(fileName.lastIndexOf("."));
                String contentType = item.getContentType();

                FileInfo fileInfo = FileInfo.builder()
                        .gid(gid)
                        .location(location)
                        .fileName(fileName)
                        .extension(extension)
                        .contentType(contentType)
                        .build();

                fileInfo = saveService.save(fileInfo);
                if (fileInfo == null) { // 파일 정보 저장 실패 경우
                    continue;
                }

                // 파일 서버 경로에 저장
                String filePath = fileInfo.getFilePath();
                File file = new File(filePath);
                item.write(file.toPath());
            }

            
        } catch (Exception e) {
            e.printStackTrace();
        }

        return gid == null ?
                Collections.EMPTY_LIST :
                infoService.getList(gid, location);
    }
}
```

### 조회 Service에 attachFiles 리스트를 추가하기
```java
@Service
@RequiredArgsConstructor
public class BoardListService {
    private final BoardMapper mapper;
    private final FileInfoService fileInfoService;

    public List<Board> process(int pageNo, int pageSize, String keyword){
        System.out.println("pageNo:" + pageNo);
        List<Board> boards = mapper.getList(pageNo, pageSize, keyword);
        System.out.println("boards.size() : " + boards.size());
        //boards.forEach(this::addBoardData);
        return boards;
    }

    public Board get(int seq){
        Board board = mapper.get(seq);
        addBoardData(board);
        return board;
    }

    private void addBoardData(Board board){
        if(board == null) {
            return;
        }

        String gid = board.getGid();
        List<FileInfo> editorFiles = fileInfoService.getListDone(gid, "editor");
        List<FileInfo> attachFiles = fileInfoService.getListDone(gid, "attach");
        board.setEditorFiles(editorFiles);
        board.setAttachFiles(attachFiles);
    }
}
```