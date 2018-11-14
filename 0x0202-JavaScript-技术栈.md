# ECMAScript 标准/规范
其最新标准为是该系列的第 8 版本（于 2017 年 6 月发布）。

## 参考文档
1. [Standard ECMA-262](http://www.ecma-international.org/publications/standards/Ecma-262.htm)
2. [The Modern Javascript Tutorial](https://javascript.info/)

# RxJS

RxJS 为处理事件提供了功能强大的函数式方法。
除了可以在 JavaScript 技术栈下使用 Rx 框架外，
在[其他多种语言](http://reactivex.io/languages.html)（如 C++，Java 等）的技术栈下也都可以使用该框架。

本章节主要探讨的是 JavaScript 技术栈下的 RxJS 框架。

## 目录

<pre>
1.0 <a href="https://www.learnrxjs.io/operators/complete.html">算符</a>
1.1 合并（Combination）
1.2 条件（Conditional）
1.3 创建（Creation）
1.4 除错（Error Handling）
1.5 多播（Multicasting）
1.6 过滤（Filtering）
1.7 转换（Transformation）
1.8 效用（Utility）

2.0 <a href="https://www.learnrxjs.io/concepts/">概念</a>

3.0 <a href="https://www.learnrxjs.io/recipes/">用例</a>
</pre>

## 参考文档

1. [Introduction · learn-rxjs](https://www.learnrxjs.io/)
2. [RxMarbles: Interactive diagrams of Rx Observables](http://rxmarbles.com/)

# Angular

Angular 以 TypeScript 为基础，建立起一个完备的前端框架。它与 AngularJS 截然不同！

Angular 不但能用于开发更加优美的 JavaScript 应用；也能用于大大减轻前端工程师开发和维护 CSS 样式表的负担，起到和 SCSS 相似的作用！

> 注意！
> 调试 Angular 应用时，你应该使用 Chrome 浏览器！

## 安装
要想安装 Angular，首先你需要安装 [Node.js](https://github.com/donizyo/Blog/wiki/2.3-%E6%90%AD%E5%BB%BA-Node.js-%E7%8E%AF%E5%A2%83#%E4%B8%8B%E8%BD%BD%E5%8F%8A%E5%AE%89%E8%A3%85)；
搭建好 Node.js 环境后，就能使用 `npm` 下载 Angular：
```bash
npm install -g @angular/cli
```

如果你希望实现异步获取服务端数据，你就需要安装 rxjs：
```bash
npm install rxjs
```

## 更新
```bash
# 更新 Angular CLI
npm update -g @angular/cli
# 更新依赖
npm outdated
npm update
```

## 创建 app
```bash
ng new <app-name> --style=scss
```
其中 `--style=scss` 会将项目默认的 CSS 预处理器设定为 scss。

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

### `src` 目录
![Angular Project Files](https://i.imgur.com/o3BJ1hz.png)

|文件|意图|
|--|--|
|`app/app.component.ts`<br>`app/app.component.html`<br>`app/app.component.css`<br>`app/app.component.spec.ts`|定义 `AppComponent`，一个 HTML 模板，一个 CSS 样式表，一个单元测试。<br>这就是根组件，在以后随着应用开发的进行，会发展成由嵌套组件（Nested component）构成的一个树。|
|`app/app.module.ts`|定义根模块（Root Module） —— `AppModule`，它能告诉 Angular 如何组装（assemble）应用。<br>虽然一开始这里面只有 `AppComponent`，但很快你就会在这里声明（declare）引用更多组件。|
|`assets/*`|在这个文件夹中，你可以放置图片等静态文件；在构建（build）你的应用时，这些文件会被批量（wholesale）复制。|
|`environments/*`|这个文件夹包含了若干个对应各自目标环境（Destination Environment）的配置文件，每一个文件都输出（export）若干个简单的配置变量（Configuration Variable）用于你的应用中。这些文件在你构建应用时会被实时（on-the-fly）替换。由此，你可以在开发（Development）和生产（Production）中，使用不同的 API 终点（endpoint）或者不同的分析令牌（analytics token）。你也许还会使用 mock 服务（提供假数据供前端开发者使用，能有效防止后端开发阻塞前端开发）。|
|`favicon.ico`|图标|
|`index.html`|HTML 首页，一般来说你不需要编辑它。当你构建应用时，CLI 会自动将所有 .js 文件和 .css 文件添加进去；也就是说，你不需要手动添加任何 `<script>` 或者 `<link>` 标签。|
|`main.ts`|这就是应用的主入口（main entry point）。它会用 [JIT 编译器](https://angular.io/guide/glossary#jit) 编译整个应用，引导运行（bootstrap）该应用的根模块，从而在浏览器中运行。你也可以使用 [AOT 编译器]，只需要在执行 `ng build` 和 `ng serve` 命令时附着 `--aot` 选项，不用改动任何代码。|
|`polyfills.ts`|不同的浏览器对 Web 标准有不同程度的支持。软填充（Polyfill）能帮助你正规化（normalize）这些差异。这样你在使用 `core-js` 和 `zone.js` 时就相当安全了，不过你要记得去检查 [服务器支持指南](https://angular.io/guide/browser-support) 获取更多信息。|
|`test.ts`|这是单元测试的主入口。它有一些特制配置不太常见，不过你也不需要去编辑它。|
|`tsconfig.app.json`|应用的 TypeScript 编译器配置|
|`tsconfig.spec.json`|单元测试的 TypeScript 编译器配置|

### 根目录
![Angular Project Files: root folder](https://i.imgur.com/QOaesoz.png)

|文件|意图|
|--|--|
|`e2e/`|在这个文件夹内包含了端对端（end-to-end）测试；端对端测试和主应用区别如此之大，以至于不应该放在 `src/` 文件夹内，它也有属于自己的 `tsconfig.e2e.json`|
|`node_modules/`|Node.js 会创建这个文件夹，并把所有第三方模块都列举在这个文件夹中的 `package.json`|
|`.angular-cli.json`|Angular CLI 的配置文件，在这个文件中，你可以设置默认值，配置构建时需要导入项目的文件。|
|`.editorconfig`|编辑器配置文件。目前（2018年3月），Github、Visual Studio 等支持，Atom、eclipse、NetBeans、Nodepad++、Sublime Text、Vim、VS Code 不支持。详细支持情况参见 [EditorConfig](http://editorconfig.org/)|
|`.gitignore`|Git 配置文件|
|`karma.conf.js`|单元测试配置文件，用于 [Karma 测试运行器](https://karma-runner.github.io/)，在你运行 `ng test` 时会被调用|
|`package.json`|npm 配置文件，列出项目使用的所有第三方程序包。你也可以在此添加 [自制脚本](https://docs.npmjs.com/misc/scripts)|
|`protractor.conf.js`|端对端测试配置文件，用于 [Protractor](http://www.protractortest.org/)，在你运行 `ng e2e` 时会被调用|
|`README.md`|项目文档|
|`tsconfig.json`|TypeScript 编译器配置文件，供你的 IDE 使用|
|`tslint.json`|Lint 配置文件，用于 [TSLink](https://palantir.github.io/tslint/) 和 [Codelyzer](http://codelyzer.com/)，在你运行 `ng lint` 时会被调用。Lint 能帮助你维护代码风格一致性|

### 参考文档
1. [Understanding the Angular CLI Workspace File](https://nitayneeman.com/posts/understanding-the-angular-cli-workspace-file/)

## 创建组件（component）
```bash
ng generate component <component-name>
```
Angular CLI 会在 `src/app/` 中创建一个新文件夹，再在其中生成四个文件：
- `<component-name>.component.css`
- `<component-name>.component.html`
- `<component-name>.component.spec.ts`
- `<component-name>.component.ts`

Angular CLI 还会更新文件 `src/app/app.module.ts`，将组件导入到其中，并把组件名添加到 `declarations` 末尾。

### `*.component.css`
用来放置专供 `<component-name>.component.html` 模板使用的样式表文件；

### `*.component.html`
这是 HTML 模板文件。毕竟 Angular 作为一款以 MVVM 模型为核心的前端框架。

### `*.component.ts`
组件的核心，提供**视图**和**业务逻辑**

##### `@Component`
`@Component` 是一个装饰函数，它指定了组件的元信息（metadata）；
执行 `ng generate component` 时，由 Angular CLI 生成的元信息有三条属性：
1. `selector` 组件的 CSS 元素选择器
<br>一般而言，开发者会在一个父组件（parent component）的 HTML 模板中调用标签 `<selector></selector>`；
从而选择器能以类型匹配方式，匹配到该组件的 HTML 模板中的所有元素；
2. `templateUrl` 组件模板文件的位置
3. `styleUrls` 组件私有 CSS 样式表的位置

##### `ngOnInit`
这是一个 [生存周期钩子（lifecycle hook）](https://angular.io/guide/lifecycle-hooks#oninit)；
Angular 会在创建组件后短时间内调用 `ngOnInit`；
你可以在这个函数中实现初始化逻辑。

##### `export`/`import`
只有用 `export` 修饰过组件类（component class），你才可以在其他文件中（比如 `AppModule`）用 `import` 导入它。

## 模板中的 Angular 表达式
与 AngularJS 相似，你可以在 HTML 模板文件中使用 `{{ x }}` 插入表达式。
比如，当你想在 `<div>` 元素中插入一个文本节点时，你可以使用以下语法：
```html
<div>{{ $AngularExpression | $AngularPipe }}</div>
```
>请注意 `|` 是 **管道操作符（pipe operator）**！

这样就能把 Angular 表达式（在通过 Angular 管道格式化后）渲染成元素 `<div>` 的子节点。

### 管道
Angular 内置了以下几个管道：
- [`DatePipe`](https://angular.io/api/common/DatePipe)

<table>
<tr><th>npm 包</th><td><a href="https://www.npmjs.com/package/@angular/common">@angular/common</a></td></tr>
<tr><th>模块</th><td>import { DatePipe } from '@angular/common';</td></tr>
<tr><th>源文件</th><td><a href="https://github.com/angular/angular/tree/5.2.8/packages/common/src/pipes/date_pipe.ts#L15-L174">common/src/pipes/date_pipe.ts</a></td></tr>
<tr><th>NgModule</th><td>CommonModule</td></tr>
</table>

`date_expression | date[:format[:timezone[:locale]]]`

- [`UpperCasePipe`](https://angular.io/api/common/UpperCasePipe)

<table>
<tr><th>npm 包</th><td><a href="https://www.npmjs.com/package/@angular/common">@angular/common</a></td></tr>
<tr><th>模块</th><td>import { UpperCasePipe } from '@angular/common';</td></tr>
<tr><th>源文件</th><td><a href="https://github.com/angular/angular/tree/5.2.8/packages/common/src/pipes/case_conversion_pipes.ts#L57-L72">common/src/pipes/case_conversion_pipes.ts</a></td></tr>
<tr><th>NgModule</th><td>CommonModule</td></tr>
</table>


- [`LowerCasePipe`](https://angular.io/api/common/LowerCasePipe)

<table>
<tr><th>npm 包</th><td><a href="https://www.npmjs.com/package/@angular/common">@angular/common</a></td></tr>
<tr><th>模块</th><td>import { LowerCasePipe } from '@angular/common';</td></tr>
<tr><th>源文件</th><td><a href="https://github.com/angular/angular/tree/5.2.8/packages/common/src/pipes/case_conversion_pipes.ts#L11-L28">common/src/pipes/case_conversion_pipes.ts</a></td></tr>
<tr><th>NgModule</th><td>CommonModule</td></tr>
</table>


- [`CurrencyPipe`](https://angular.io/api/common/CurrencyPipe)

<table>
<tr><th>npm 包</th><td><a href="https://www.npmjs.com/package/@angular/common">@angular/common</a></td></tr>
<tr><th>模块</th><td>import { CurrencyPipe } from '@angular/common';</td></tr>
<tr><th>源文件</th><td><a href="https://github.com/angular/angular/tree/5.2.8/packages/common/src/pipes/number_pipe.ts#L96-L157">common/src/pipes/number_pipe.ts</a></td></tr>
<tr><th>NgModule</th><td>CommonModule</td></tr>
</table>

`number_expression | currency[:currencyCode[:display[:digitInfo[:locale]]]]`

- [`PercentPipe`](https://angular.io/api/common/PercentPipe)

<table>
<tr><th>npm 包</th><td><a href="https://www.npmjs.com/package/@angular/common">@angular/common</a></td></tr>
<tr><th>模块</th><td>import { PercentPipe } from '@angular/common';</td></tr>
<tr><th>源文件</th><td><a href="https://github.com/angular/angular/tree/5.2.8/packages/common/src/pipes/number_pipe.ts#L58-L95">common/src/pipes/number_pipe.ts</a></td></tr>
<tr><th>NgModule</th><td>CommonModule</td></tr>
</table>

`number_expression | percent[:digitInfo[:locale]]`

你还可以查看管道的 [官方文档](https://angular.io/guide/pipes)

## 单向绑定 & 双向绑定
对于 HTML 元素 `<input>`，我们可以将它的值（value）和 TypeScript 脚本中的变量绑定起来，这也是视图（View）和模型（Model）间的绑定。

双向绑定是指，当与 `<input>` 绑定的变量变化时，`<input>` 的值也会变化；当 `<input>` 的值变化的同时，与之绑定的变量也会变化。
```html
<input [(ngModel)]="$variableName">
```

单项绑定是指，当与 `<input>` 绑定的变量变化时，`<input>` 的值也会变化；当 `<input>` 的值变化的同时，与之绑定的变量**不**会变化。
```html
<input [ngModel]="$variableName">
```

不过，还要注意与侦听 DOM 事件相**区别**：
```html
<input (click)="onClick()">
```

**注意**：
`ngModel` 默认是不被导入自动生成的 Angular 项目的。
要想让上述两种绑定方式生效，就应该在文件 `./src/app/app.module.ts` 中导入 `ngModel` 指令（directive）：
```ts
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';

import { FormsModule } from '@angular/forms';

@NgModule({
  declarations: [
    AppComponent
  ],
  imports: [
    BrowserModule,
    FormsModule
  ],
  providers: [
  ],
  bootstrap: [AppComponent]
})
```

## `*ngFor` 与 `*ngIf`
```html
# 遍历列表变量
<li *ngFor="let entry of entries"> ... </li>

# 条件控制
<div *ngIf="$AngularBooleanExpression"> ... </div>
```

## `@Input`
如果你想在一个模板中嵌套另一个模板，你可以直接在前者中添加后者的标签 `<inner-selector>`。

如果你还希望外层模板向内层模板传递参数，那么你需要在外层模板中添加赋值语句：
```html
<app-$appName [$innerVariable]="$outterVariable"></app-$appName>
```

接下来在内层组件的 TypeScript 文件中导入 `@Input`：
```ts
import { Component, OnInit, Input } from '@angular/core';
```
用 `@Input` 来修饰声明的变量：
```ts
@Input $variableName: $variableType;
```

## 组件间的通信机制 —— 服务（Service）
在 Angular 框架下，每一个组件都几乎是完全独立的；
通常情况下，同一个应用中的各个组件并不知道相互的存在；
为了实现组件间通信，Angular 提出了服务的概念：
```
在两个组件的定义文件中都**导入**同一个服务，
并在两个组件的定义类的**构建函数** `constructor` 的参数表中添加服务作为**私有参数**，
服务会把自己注入到这两个作用域中；
组件通过调用服务提供的方法（函数），改变其状态（变量），最终实现组件间通信。
```
要想创建一个服务，你可以执行以下指令：
```bash
ng generate service What --module=app
```
Angular CLI 会在 `src/app/` 生成一个 `What.service.ts` 文件：
```ts
import { Injectable } from '@angular/core';

@Injectable()
export class WhatService {

  constructor() { }

}
```
Angular CLI 还会更新 `src/app/app.module.ts`
>通过在指令中添加 `--module=app`，
>你可以告诉 Angular CLI 自动向 `app.module.ts` 添加 `providers` 记录；
>或者你可以能手动添加 `providers` 记录；
>除非你暂时不希望提供该服务。

你除了可以在组件导入服务，还可以在服务中注入服务！

## 异步消息处理 —— `rxjs`
[RxJS](http://reactivex.io/rxjs/) 是一款第三方库；利用 `Observable`，让异步或者回调代码的编写变得更容易。

## 创建路由
路由（Route）是 Angular 和前辈 AngularJS 中都十分重要的概念；
理解路由对于编写 SPA（单页应用，Single Page Application）具有重要意义。
有了路由，你就能将 URL 和视图联系起来。

要想创建一个路由文件，你可以执行以下指令：
```bash
ng generate module app-routing --module=app
```
>指令后附着 `--module=app` 会让 Angular CLI 在 `app.module.ts` 中的 `imports` 数组中添加路由模块。

按理说，生成的路由文件应该如下：
```ts
import { NgModule } from '@angular/core';
import { CommonModule } from '@angular/common';

@NgModule({
  imports: [
    CommonModule
  ],
  declarations: []
})
export class AppRoutingModule { }
```

你需要对它稍加改动：
```ts
import { NgModule }             from '@angular/core';
import { RouterModule, Routes } from '@angular/router';

import { $AngularComponent }      from './<...>';

const routes: Routes = [
  { path: '', component: $index },            // 主页
  { path: '$path', component: $component }
];

@NgModule({
  imports: [ RouterModule.forRoot(routes) ],
  exports: [ RouterModule ]
})
export class AppRoutingModule {}
```

### 路由链接
以下面这个 HTML 片段为例
```html
<nav>
  <a routerLink="/page-A">页面 A</a>
  <a routerLink="/page-B">页面 B</a>
</nav>
```
可以看出 `routerLink` 是模板中实现路由的关键！

### 路由参数化
路由的匹配文本 `path` 还可以解析带有参数的 URL：
```ts
{ path: 'pets/page/:id', component: PetListComponent },
```
接下来在组件定义文件中导入以下两个类：
```ts
import { ActivatedRoute } from '@angular/router';
import { Location } from '@angular/common';
```
并在组件类的构建函数的参数列表中注入这两个类的实例。

其中，
`ActivatedRoute` 包含了有关当前页面的路由实例的信息，即路由中的参数（如 `:id`）；
`Location` 则负责和浏览器打交道，可以用来后退到上一页：
```ts
this.location.back();
```



## 国际化（Internationalization）
Angular 对国际化进行的简化有以下几个方面：
- 以当地格式显示日期、数字、百分比、货币；
- 翻译组件模板中的文本；
- 处理单词的复数形式；
- 处理选择性文本。

### 运行国际化 Angular 应用
对于 AOT 模式下的 Angular 应用，可以使用 Angular CLI 运行：

```bash
ng serve --aot --locale <locale.name>
```

对于 JIT 模式下的 Angular 应用，可以在主模块 `src/app/app.module.ts` 中定义 `LOCALE_ID` 提供者（provider），如下所示：

```ts
import { LOCALE_ID, NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';

import { AppComponent } from '../src/app/app.component';

@NgModule({
  imports: [ BrowserModule ],
  declarations: [ AppComponent ],
  providers: [ { provide: LOCALE_ID, useValue: '<locale.name>' } ],
  bootstrap: [ AppComponent ]
})
export class AppModule { }
```

其中 `<locale.name>` 可取的值如下表所示：

|Locale name|Old locale id|New locale id|
| --- | --- | --- |
|Indonesian|in|id|
|Hebrew|iw|he|
|Romanian Moldova|mo|ro-MD|
|Norwegian Bokmål|no, no-NO|nb|
|Serbian Latin|sh|sr-Latn|
|Filipino|tl|fil|
|Portuguese Brazil|pt-BR|pt|
|Chinese Simplified|zh-cn, zh-Hans-CN|zh-Hans|
|Chinese Traditional|zh-tw, zh-Hant-TW|zh-Hant|
|Chinese Traditional Hong Kong|zh-hk|zh-Hant-HK|
> `<locale.name>` 取值完整列表参见： [the Angular repository](https://github.com/angular/angular/tree/master/packages/common/locales)



# 参考文档
## Angular
1. [Angular - QuickStart](https://angular.io/guide/quickstart)
2. [Angular - Tutorial: Tour of Heroes](https://angular.io/tutorial)
3. [Angular - css preprocessors](https://github.com/angular/angular-cli/wiki/stories-css-preprocessors)
4. [Angular 2 教程 | 菜鸟教程](http://www.runoob.com/angularjs2/angularjs2-tutorial.html)
5. [Introducing Advanced Angular Component Patterns](https://blog.angularindepth.com/introducing-advanced-angular-component-patterns-13e102e6bbfc)

## mock 服务
1. [EasyMock](http://easymock.org/)
2. [MockServer](http://www.mock-server.com/)
