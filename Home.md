`<div id="api-SLID-getAppCode">`
        
  `<article id="api-SLID-getAppCode-3.0.0" data-group="SLID" data-name="getAppCode" data-version="3.0.0">`
    `<div class="pull-left">`
      `<h1>SLID - Получение кода приложения</h1>`
    `</div>`
    `<div class="pull-right">`
      `<div class="btn-group">`
        `<button class="version btn dropdown-toggle" data-toggle="dropdown">`
          `<strong>3.0.0</strong> <span class="caret"></span>`
        `</button>`
        `<ul class="versions dropdown-menu open-left">`
          `<li class="disabled"><a href="#">сравнить с:</a></li>`
          `<li class="version"><a href="#">3.0.0</a></li>`
        `</ul>`
      `</div>`
    `</div>`
    `<div class="clearfix"></div>`

      `<p></p><p>Получение кода приложения для дальнейшего получения токена. Идентификатор приложения и пароль выдаются контактным лицом СтарЛайн.</p><p></p>`

    `<pre class="prettyprint language-html prettyprinted" data-type="get" style=""><code><span class="pln">/apiV3/application/getCode</span></code></pre>`


      `<ul class="nav nav-tabs nav-tabs-examples">`
          `<li class="active">`
            `<a href="#examples-SLID-getAppCode-3_0_0-0">Пример выполнения запроса с помощью curl:</a>`
          `</li>`
      `</ul>`

      `<div class="tab-content">`
        `<div class="tab-pane active" id="examples-SLID-getAppCode-3_0_0-0">`
          `<pre class="prettyprint language-curl prettyprinted" data-type="curl" style=""><code><span class="pln">curl </span><span class="pun">-</span><span class="pln">i </span><span class="str">"http://dev-id.starline.ru/apiV3/application/getCode?appId=2&amp;secret=d1e0c6cbd6c93999e5072cee4deed9c9"</span></code></pre>`
        `</div>`
      `</div>`

    

    
      `<h2>Параметр</h2>`
      `<table>`
        `<thead>`
          `<tr>`
          `<th style="width: 30%">Название</th>`
            `<th style="width: 10%">Тип</th>`
            `<th style="width: 60%">Описание</th>`
          `</tr>`
        `</thead>`
        `<tbody>`
          `<tr>`
            `<td class="code">appId</td>`
              `<td>`
                `String`
              `</td>`
            `<td>`
            `<p>идентификатор приложения</p>`
            
            
                        `</td>`
          `</tr>`
          `<tr>`
            `<td class="code">secret</td>`
              `<td>`
                `String`
              `</td>`
            `<td>`
            `<p>md5 от пароля приложения</p>`
            
            
                        `</td>`
          `</tr>`
        `</tbody>`
      `</table>`



    
      `<h2>Success 200</h2>`
      `<table>`
        `<thead>`
          `<tr>`
          `<th style="width: 30%">Название</th>`
            `<th style="width: 10%">Тип</th>`
            `<th style="width: 60%">Описание</th>`
          `</tr>`
        `</thead>`
        `<tbody>`
          `<tr>`
            `<td class="code">state</td>`
              `<td>`
                `Int`
              `</td>`
            `<td>`
            `<p>Статус выполнения операции, 1 - запрос выполнен корректно</p>`
            
            
                        `</td>`
          `</tr>`
          `<tr>`
            `<td class="code">desc</td>`
              `<td>`
                `Object`
              `</td>`
            `<td>`
            `<p>Данные запроса</p>`
            
            
                        `</td>`
          `</tr>`
          `<tr>`
            `<td class="code">&nbsp;&nbsp;code</td>`
              `<td>`
                `String`
              `</td>`
            `<td>`
            `<p>Код, необходимый для получения токена</p>`
            
            
                        `</td>`
          `</tr>`
          `<tr>`
            `<td class="code">&nbsp;&nbsp;message <span class="label label-optional">необязательный</span></td>`
              `<td>`
                `String`
              `</td>`
            `<td>`
            `<p>Описание ошибки</p>`
            
            
                        `</td>`
          `</tr>`
        `</tbody>`
      `</table>`

      `<ul class="nav nav-tabs nav-tabs-examples">`
          `<li class="active">`
            `<a href="#success-examples-SLID-getAppCode-3_0_0-0">Success:</a>`
          `</li>`
      `</ul>`

      `<div class="tab-content">`
        `<div class="tab-pane active" id="success-examples-SLID-getAppCode-3_0_0-0">`
        `<pre class="prettyprint language-json prettyprinted" data-type="json" style=""><code><span class="pun">Успешно</span><span class="pln"> </span><span class="pun">выполненный</span><span class="pln"> </span><span class="pun">запрос</span><span class="pln">`
`HTTP</span><span class="pun">/</span><span class="lit">1.1</span><span class="pln"> </span><span class="lit">200</span><span class="pln"> OK`
`</span><span class="pun">{</span><span class="pln">`
    `</span><span class="str">"state"</span><span class="pun">:</span><span class="lit">1</span><span class="pun">,</span><span class="pln">`
    `</span><span class="str">"desc"</span><span class="pun">:</span><span class="pln">`
    `</span><span class="pun">{</span><span class="pln">`
        `</span><span class="str">"code"</span><span class="pun">:</span><span class="str">"3ca3ae6d958508450b54fc6f29a48877"</span><span class="pln">`
    `</span><span class="pun">}</span><span class="pln">`
`</span><span class="pun">}</span></code></pre>`
        `</div>`
      `</div>`


    
      `<h2>Error 4xx</h2>`
      `<table>`
        `<thead>`
          `<tr>`
          `<th style="width: 30%">Название</th>`
            
            `<th style="width: 70%">Описание</th>`
          `</tr>`
        `</thead>`
        `<tbody>`
          `<tr>`
            `<td class="code">ErrorSecret</td>`
            `<td>`
            `<p>неверный пароль приложения</p>`
            
            
                        `</td>`
          `</tr>`
          `<tr>`
            `<td class="code">AppNotFound</td>`
            `<td>`
            `<p>приложение appId не найдено</p>`
            
            
                        `</td>`
          `</tr>`
        `</tbody>`
      `</table>`

      `<ul class="nav nav-tabs nav-tabs-examples">`
          `<li class="active">`
            `<a href="#error-examples-SLID-getAppCode-3_0_0-0">ErrorSecret:</a>`
          `</li>`
      `</ul>`

      `<div class="tab-content">`
        `<div class="tab-pane active" id="error-examples-SLID-getAppCode-3_0_0-0">`
        `<pre class="prettyprint language-json prettyprinted" data-type="json" style=""><code><span class="pun">Некорректный</span><span class="pln"> </span><span class="pun">пароль</span><span class="pln"> </span><span class="pun">приложения</span><span class="pln">`
`HTTP</span><span class="pun">/</span><span class="lit">1.1</span><span class="pln"> </span><span class="lit">200</span><span class="pln"> OK`
`</span><span class="pun">{</span><span class="pln">`
    `</span><span class="str">"state"</span><span class="pun">:</span><span class="lit">0</span><span class="pun">,</span><span class="pln">`
    `</span><span class="str">"desc"</span><span class="pun">:</span><span class="pln">`
    `</span><span class="pun">{</span><span class="pln">`
        `</span><span class="str">"message"</span><span class="pun">:</span><span class="str">"Error secret."</span><span class="pln">`
    `</span><span class="pun">}</span><span class="pln">`
`</span><span class="pun">}</span></code></pre>`
        `</div>`
      `</div>`



    
      `<h2>Отправить тестовый запрос</h2>`
      `<form class="form-horizontal">`
        `<fieldset>`
          `<div class="control-group">`
            `<div class="controls">`
              `<div class="input-prepend">&gt;`
                `<span class="add-on">URL</span>`
                `<input type="text" class="input-xxlarge sample-request-url" value="https://dev-id.starline.ru/apiV3/application/getCode">`
              `</div>`
            `</div>`
          `</div>`


          `<h3>Parameters</h3>`
            `<h4><input type="radio" data-sample-request-param-group-id="sample-request-param-0" name="SLID-getAppCode-3_0_0-sample-request-param" value="0" class="sample-request-param sample-request-switch" checked=""> Parameter</h4>`
            `<div class="SLID-getAppCode-3_0_0-sample-request-param-fields">`
              `<div class="control-group">`
                `<label class="control-label" for="sample-request-param-field-appId">appId</label>`
                `<div class="controls">`
                  `<div class="input-append">&gt;`
                    `<input type="text" placeholder="appId" class="input-xxlarge sample-request-param" data-sample-request-param-name="appId" data-sample-request-param-group="sample-request-param-0">`
                    `<span class="add-on">String</span>`
                  `</div>`
                `</div>`
              `</div>`
              `<div class="control-group">`
                `<label class="control-label" for="sample-request-param-field-secret">secret</label>`
                `<div class="controls">`
                  `<div class="input-append">&gt;`
                    `<input type="text" placeholder="secret" class="input-xxlarge sample-request-param" data-sample-request-param-name="secret" data-sample-request-param-group="sample-request-param-0">`
                    `<span class="add-on">String</span>`
                  `</div>`
                `</div>`
              `</div>`
            `</div>`

          `<div class="control-group">`
            `<div class="controls">`
              `<button class="btn btn-default sample-request-send" data-sample-request-type="GET">Отправить</button>`
            `</div>`
          `</div>`

          `<div class="sample-request-response" style="display: none;">`
            `<h3>`
              `Ответ`
              `<button class="btn btn-small btn-default pull-right sample-request-clear">X</button>`
            `</h3>`
            `<pre class="prettyprint language-json prettyprinted" data-type="json" style=""><code class="sample-request-response-json"></code></pre>`
          `</div>`

        `</fieldset>`
      `</form>`


  `</article>`

      `</div>`