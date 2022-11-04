### 🔍 Overview

This wiki page is for the models used within Staffify.

### 🧑‍💼 Employee

| File |
| --- |
| [~\Staffify\Models\Data\Employee.cs](https://github.com/zachsanford/WRM-Software-Assessment/blob/main/Staffify/Models/Data/Employee.cs) |

This model is used throughout Staffify. It is based off of the requirements of the assessment. The only extra property that I added to it, is the `Id` property. This property is used for the [database](https://github.com/zachsanford/WRM-Software-Assessment/wiki/Database#-setting-up) as the unique key for the Employee table.

The model features data annotations for the purpose of form validation.

### 📝 AppSingletonData

| File |
| --- |
| [~\Staffify\Services\AppSingletonData.cs](https://github.com/zachsanford/WRM-Software-Assessment/blob/main/Staffify/Services/AppSingletonData.cs) |

The AppSingletonData model is designed to hold data for the user session. This is added as a [builder service](https://github.com/zachsanford/WRM-Software-Assessment/wiki/Builder) and be used to pass data between pages. As of now there is only one property, but others can be added to it as the web application grows.