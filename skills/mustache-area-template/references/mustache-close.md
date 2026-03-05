## вызовет ошибки

``` 
{{#compare OPPORTUNITY '==' '0.00'}}zero{{/compare}}{{#compare OPPORTUNITY '<'' '0'}}negative{{/compare}}
```

## ошибка

``` 
<a href="/crm/company/details/{{ID}}/" class="open-smart" data-ent="deal" data-id="{{ID}}">{{{ID | entitylink : 'deal'}}}</a>
```
верно
``` 
{{{ID | entitylinkstart : 'deal'}}}{{ID}}{{{ | linkend}}}
```
или
``` 
<a href="/crm/company/details/{{ID}}/" class="open-smart" data-ent="deal" data-id="{{ID}}">{{ID}}</a>
```