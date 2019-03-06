Signalgo visual studio extenstion let you to customize generated models in client side, for example server model has "Id" and "Name" properties but you want add "IsEdited" as new property.as you know if you change generated references and classs directly you will lost everything after update services,but in this tutorial you will change generated models without lost anythings.

## Step 1
Create ModelsMap Folder in your client project that has your signalgo generated services.


## Step 2
Add a class in ModelsMap folder that you want customize your model, for example if your model name is LanguageInfo, add LanguageInfoMap.cs in ModelsMap folder.

## Step 3
Use ModelMapp attribute over your LanguageInfoMap class and inheritance LanguageInfo for LanguageInfoMap class.

Source example:
```csharp
    [ModelMapp(typeof(LanguageInfo))]
    public class LanguageInfoMap : LanguageInfo
    {
        private bool _IsEdited;

        public bool IsEdited
        {
            get
            {
                return _IsEdited;
            }
            set
            {
                if (_IsEdited != value)
                {
                    _IsEdited = value;
                    OnPropertyChanged(nameof(IsEdited));
                }
            }
        }
    }
```

## Step 4
Update your signalgo service generated,for update right click on your added service in "Connected Services" folder and select "Update Signalgo Service".

And after update you will see your LanguageInfo class has IsEdited property in client side but server model has not IsEdited property.