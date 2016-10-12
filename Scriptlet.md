## scriptlet :  Script + Applet
url에 "javascript:/*...코드*/"와 같은 형식으로 자바스크립트를 사용할 수 있다.

### 예제1 - 아래 코드를 북마크(즐겨찾기)에 등록

화면을 구성하는 element의 영역을 표시 및 삭제 가능하도록 하는 scriptlet

    javascript:function doHighlight(){this.style.outline="3px solid red"}function noHighlight(){this.style.outline="1px solid red"}function addXArea(e){document.querySelectorAll(e).forEach(function(e){var t=e.offsetLeft+e.offsetWidth-20,o=e.offsetTop,i=document.createElement("span");i.classList.add("removeArea"),i.innerHTML='<div style="background-color:silver;color:white;width:20px;height:20px;position:absolute;text-align:center;font-size:13px;z-index:1000;cursor:pointer;left:'+t+"px;top:"+o+'px;" onclick="javascript:this.parentElement.parentElement.remove();allHtmlInit()">X</div>',e.appendChild(i),e.style.outline="1px solid red",e.addEventListener("mouseover",doHighlight),e.addEventListener("mouseleave",noHighlight)})}function removeXArea(){document.querySelectorAll(".removeArea").forEach(function(e){e.remove()})}function allHtmlInit(e){removeXArea();var t=e||["div","p","table","nav","li","footer"];t.forEach(function(e){addXArea(e)})}allHtmlInit();

### 예제2 - 아래 코드를 북마크(즐겨찾기)에 등록

예제1 기능 해제

    javascript:function removeXArea() { document.querySelectorAll('.removeArea').forEach(function(_this){ _this.remove(); }); } function removeLine(ele) { document.querySelectorAll(ele).forEach(function(_this){ _this.style.outline = ''; _this.removeEventListener('mouseover', doHighlight); _this.removeEventListener('mouseleave', noHighlight); }); } function removeOutline(p_eles) { var eles = p_eles || ['div', 'p', 'table', 'nav', 'li', 'footer']; eles.forEach(function (_this) { removeLine(_this); }); }; removeXArea(); removeOutline();