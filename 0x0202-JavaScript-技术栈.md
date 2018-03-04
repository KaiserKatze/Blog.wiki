# Angular

## 安装
要想安装 Angular，首先你需要安装 [Node.js](https://github.com/donizyo/Blog/wiki/2.3-%E6%90%AD%E5%BB%BA-Node.js-%E7%8E%AF%E5%A2%83#%E4%B8%8B%E8%BD%BD%E5%8F%8A%E5%AE%89%E8%A3%85)；
搭建好 Node.js 环境后，就能使用 `npm` 下载 Angular：
```bash
npm install -g @angular/cli
```

## 创建 app
```bash
ng new <app-name>
```

## 运行 app
```bash
cd <app-name>
# 附着 `--open` 参数，会打开默认浏览器并进入 app 默认侦听地址
ng serve --open
# 如果想要改变侦听地址，可以使用以下指令、
ng serve --host 0.0.0.0 --port 8080
```
默认侦听 IP 和端口是 127.0.0.1:4200。

打开浏览器后，你能看见 Angular 的默认欢迎界面。

## 编辑 Angular 组件
`ng` 命令行界面（以下简称 CLI）已经自动为你创建了第一个 Angular 组件（component）。
这是一个根组件（root component），叫做 `app-root`。
你可以在 `./src/app/app.component.ts` 文件中找到它，并对之进行修改：
```ts
export class AppComponent {
  title = 'My First Angular App';
}
```
每当你保存改动以后，浏览器就会自动重载。

你还可以改动默认欢迎界面的样式表 `./src/app/app.component.css`。
一切都与普通 CSS 文件无异。

## 回顾项目文件
![Angular Project Files](https://i.imgur.com/o3BJ1hz.png)

|文件|意图|
|--|--|
|`app/app.component.ts`<br>`app/app.component.html`<br>`app/app.component.css`<br>`app/app.component.spec.ts`|定义 `AppComponent`，一个 HTML 模板，一个 CSS 样式表，一个单元测试。<br>这就是根组件，在以后随着应用开发的进行，会发展成由嵌套组件（Nested component）构成的一个树。|
|`app/app.module.ts`|定义根模块（Root Module） —— `AppModule`，它能告诉 Angular 如何组装（assemble）应用。<br>虽然一开始这里面只有 `AppComponent`，但很快你就会在这里声明（declare）引用更多组件。|
|`assets/*`|在这个文件夹中，你可以放置图片等静态文件；在构建（build）你的应用时，这些文件会被批量（wholesale）复制。|
|`environments/*`|这个文件夹包含了若干个对应各自目标环境（Destination Environment）的配置文件，每一个文件都输出（export）若干个简单的配置变量（Configuration Variable）用于你的应用中。这些文件在你构建应用时会被实时（on-the-fly）替换。由此，你可以在开发（Development）和生产（Production）中，使用不同的 API 终点（endpoint）或者不同的分析令牌（analytics token）。你也许还会使用 mock 服务（提供假数据供前端开发者使用，能有效防止后端开发阻塞前端开发）。|


# 参考文档
## mock 服务
1. [EasyMock](http://easymock.org/)
2. [MockServer](http://www.mock-server.com/)
