# 测试页面数据转换成api调用的数据
测试页面使用表单完成的api接口测试，但是真实使用api时，我们需要使用json格式，这里我就表单项在http中的表现形式说明一下。

## Parameter Type 字段
每个表单项都有一个 `Parameter Type` 字段， 这个字段告诉我们这个表单项在http的表现形式。

- `header`： 表现在http的请求头中，在请求头中会多出一个和表单项名字一样字段。例如你在表单`Authorization`这一项中填写了`Token 253479262d3e8c157c275b7c81c252ddc2e0cd3b`，你在http请求中就需要在request header中添加 `Authorization: Token 253479262d3e8c157c275b7c81c252ddc2e0cd3b
` 才能达到和测试页面一样的效果。
- `path`：表现在url中，例如，`PATCH /api/v1/hr/info/{username}/` 中表单中的`username` 会替换掉url中的`{usrname}`。
- `query`：在url中以 `?` 后的参数出现。例如，`GET /api/v1/resume/` 中的 `labelIds` 填入2,3后，request的url就变成 `http://115.159.44.234:8010/api/v1/resume/?labelIds=2%2C3` 了。 
- `form`：在json中添加名字和表单项一样的键即可。
- `body`：以文本的形式发送即可，不需要改变。