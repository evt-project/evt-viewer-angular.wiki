Ui Configuration (`ui_config.json`) allows to set the configuration closely related to the UI, such as the default language, the default/available theme(s), etc. 

* `localization: boolean;`, whether to have localization buttons to allow language change at runtime
* `defaultLocalization: 'it' | 'en'`, the code of the default language to be used (for the moment only italian and english are available).
* `availableLanguages: Language[]`
  * Each language should be defined as follows:
    ```
    {
        code: 'it' | 'en';
        label: string;
        enabled: boolean;
    }
    ```
* `entitiesSelectItems: EntitiesSelectItemGroup[];`
  * Each item group should be defined as follows:
    ```
    {
        label: string;
        items: EntitiesSelectItem[];
        disabled?: boolean;
    }
    ```
    * And each item should be defined as follows:
      ```
      {
          label: string;
          value: string;
          color?: string;
          disabled?: boolean;
      }
      ```
      the `value` will be used to identify the items to be selected, thus you should indicate the tag name and eventual attributes in the form `tagName[attribute='value']` (e.g. `"persName[type='episcopus']"`). Multiple values should be divided by a comma (e.g. `"placeName,geogName"`).