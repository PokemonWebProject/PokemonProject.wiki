# 게시판 본문 작성 용 에디터 붙이기와 파일 첨부 기능을 위한 javascript 핵심 코드 


게시판 본문 작성용 textarea 태그의 아이디가 artBody 이므로 도큐먼트의 DOMContentLoaded 에 리스너가 동작해서  에디터요소를 만들어준다.

class가 file-upload 인 버튼의 클릭이벤트에 파일업로드 기능을 아래 코드와 같이 붙인다 


```js
window.addEventListener("DOMContentLoaded", function() {

    ClassicEditor.create(document.getElementById("artBody"), {
            height: 350
        })
        .then((editor) => {
            window.editor = editor;
        });
    /*파일업로드버튼 처리 */
    const fileUploadButtons = document.getElementsByClassName("file-upload");
    // <input type='file'>
    const fileEl = document.createElement("input");
    fileEl.type = 'file';
    fileEl.multiple = true;

    // gid
    const gidEl = document.querySelector("input[name='gid']");
    const gid = gidEl ? gidEl.value : Date.now();

    for (const el of fileUploadButtons) {
        el.addEventListener("click", function() {
            // editor - 에디터에 추가될 이미지, attach - 첨부 파일
            const location = this.classList.contains("editor") ? "editor" : "attach";
            fileEl.location = location;
            fileEl.value = "";
            fileEl.click();
        });
    }
 
   ....
```