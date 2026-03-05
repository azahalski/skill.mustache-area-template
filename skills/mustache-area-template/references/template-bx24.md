# получение справочника стадий

ENTITY_ID: "DEAL_STAGE" - сделки

```js 
window.AwzBx24Proxy.callApi(
    "crm.status.list",
    {
        order: { SORT: "ASC" },
        filter: { ENTITY_ID: "DEAL_STAGE" }
    },
    function(result) {
        var items = result['result'];
        /* [{"ID": "87","ENTITY_ID": "DEAL_STAGE","STATUS_ID": "NEW","NAME": "Новая","COLOR": "#39A8EF"}] */
    }
);
```

