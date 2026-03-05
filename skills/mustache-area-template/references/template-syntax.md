# предустановленные шаблоны-замены

## ссылка на редактирование данных

```
edit: {{#editlinks}}<a data-ent="placement" href="{{link}}" class="open-smart open-change-custom">{{title}}</a>{{/editlinks}}
```

рендер:

```html
edit: <a data-ent="placement" href="ссылка" class="open-smart open-change-custom">Все задачи</a>
```

## ссылка на задачу

```
{{{id | entitylinkstart : 'task'}}}{{title}}{{{ | linkend}}}</a>
```

рендер

```html
<a href="ссылка" data-ent="task" data-id="12428" class="open-smart">Название задачи</a>
```

## ссылка на ответственного

```
{{{createdBy | user}}} {{{closedBy | user}}}
```

рендер

```html
<div data-type="awz_user" data-id="1" class="awz-autoload-field awz-autoload-awz_user-1 awz-autoload-user-1 awz-loaded-field"><div class="tasks-grid-username-wrapper"><a href="ссылка" class="tasks-grid-username open-smart" data-ent="awz_user" data-id="1"><span class="tasks-grid-avatar ui-icon ui-icon-common-user"><i style="background-image: url('https://cdn-ru.bitrix24.by/b10815884/main/d80/d800fe81c27a442c628fe89b016e0394/foto-003.png')"></i></span><span class="tasks-grid-username-inner">Ответственный</span><span class="tasks-grid-filter-remove"></span></a></div></div>
```

# примеры полных шаблонов

## вывод таблицы задач с ответственным, ссылкой на редактирование и подсчетом общего времени

```
<div class="my-wrap-fields">#FIELDS#</div>
<style>.my555 {width:100%;}.my555 td, .my555 th {padding:5px;border:1px solid #000;}.my555 th{background:#000;color:#fff;}
.custom-user-wrap{display:block;clear:both;padding-top:5px;margin-top:5px;border-top:1px dotted #000000;}
</style>||| 
<table class="my555">
<tr><th>Задача</th><th>Время, мин.</th></tr>
{{#rows}}
<tr>
<td>{{{id | entitylinkstart : 'task'}}}{{title}}{{{ | linkend}}}</div>
<div class="custom-user-wrap">
{{{createdBy | user}}} {{{closedBy | user}}}
</div>
</td>
<td style="text-align:center;">{{durationFact | mtohour}}</td>
</tr>
{{/rows}}
<tr>
<td><b>Итого минут:</b></td><td style="text-align:center;"><b>{{cntSumm.durationFact | mtohour}}</b></td>
</tr>
</table>
<br>Изменить значения: {{#editlinks}}<a data-ent="placement" href="{{link}}" class="open-smart open-change-custom">{{title}}</a>{{/editlinks}}
```

## вывод свойства типа html сущности списка и ссылки на его редактирование

```
<style>.my-wrap-fields img {max-width:100%;height:auto;}</style><div class="my-wrap-fields">#FIELDS#</div>|||
{{#rows}}<a href="">изменить</a><br>{{{PROPERTY_104_2}}}{{/rows}}
```