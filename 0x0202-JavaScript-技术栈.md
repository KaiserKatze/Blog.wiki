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
![Angular Project Files](https://imgur.com/o3BJ1hz)