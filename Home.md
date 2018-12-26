### 移动端文件下载探索
## get方式
1. src方式
2. ajax请求

## post方式
1. base64
2. blob
3. 虚拟表单 
var form = document.createElement("form"); //定义一个form表单
        form.style.display = "none";
        form.method = "post";
        form.action = `${
          this.$axios.defaults.baseURL
        }/SmartFollowUpManage/ExportExcel`;
        var input = document.createElement("input");
        input.type = "hidden";
        input.name = "dataJson";
        input.value = JSON.stringify(exportData);
        form.append(input);
        document.body.appendChild(form);
        form.submit(); //表单提交
