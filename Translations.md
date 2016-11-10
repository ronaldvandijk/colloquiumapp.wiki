# Vertalingen in Applicatie
Vertalingen moeten gedaan worden met de `trans('key')` 

zie: [Laravel Translations Documentation](https://laravel.com/docs/5.3/localization)

## Veel voorkomende vertalingen
Omdat je vaak vertalingen tegenkomt die veel gebruikt worden (create,read,update,delete) is er een `common.php` vertalingsbestand gemaakt met standaard vertalingen. Check deze eerst voordat je gaat vertalen.

## Dynamische vertalingen
Soms wil je vertalingen gebruiken met parameters. Hier beneden zie je hoe ik dat heb opgelost voor ThemeController

**file: lang/en/common.php**

```
return [
    /** Attributes */
    'id' => 'ID',

    /** Messages (Buttons, Flash messages) */
    /** CRUD messages */
    'update' => 'Update',
    'delete' => 'Delete',
    'create' => 'Create',

    'submit' => 'Submit',

    'modelupdate' => 'Update :modelName',
    'modeldelete' => 'Delete :modelName',
    'modelcreate' => 'Create :modelName',

    'overview' => 'Overview',
];
```

`{{ trans('common.modelcreate', ['modelName' => trans('admin/theme.modelname')]) }}`


Uitkomst is dan "Create Theme"


