Выводит таблицу с названием задачи, ответственным и временем выполнения.
Содержит ссылку на добавление и изменение задач и общую сумму времени.
```html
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