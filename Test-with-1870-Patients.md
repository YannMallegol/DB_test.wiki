## First step: open the shell

**This must all be using Python3**

```
cd /neuro/users/nicolas.charlet/CodeYann/Database/python_test/mysite

```

`manage.py shell` 

### Second step: import tables

Before making queries, it needed to import tables in the shell.

`from polls.models import Patient, Study, Series, MR_Params, US_Params, CT_Params, User, Group`

## make queries

Most of queries have the same architecture : `TableName.objetcs.filter(attribute='')`

### examples of queries : 

`Patient.objects.all()` return all patients

`Patient.objects.filter(PatientAge='007Y')` return all patients containing in the patient table who have 7 years old. 


### It possible to add another filter:


`Patient.objects.filter(PatientAge='007Y',PatientSex='F')` return all patients who have these two characteristics.

### if you can see all results in the shell, use `list()`:

`list(Patient.objects.filter(PatientAge='007Y'))`

### if you want to see all Series that contain 'DIFFUSION' in their table, use `__contains`:

`Series.objects.filter(SeriesDescription__contains='DIFFUSION')`

### If you want to add another filter:

`Series.objects.filter(SeriesDescription__contains='DIFFUSION',SeriesNumber='10')`

### If you want to exclude some information, use `exclude()`:

`list(Series.objects.exclude(SeriesDescription__contains='MR'))` return all Series that don't contains MR in their 'SeriesDescription'.

### If you know that there is only one result, use `get()`:

`Patient.objects.get(PatientID__contains='468491')`


### Find all Patients with exactly a given series

```
q = Patient.objects.filter(study__series__SeriesDescription='DIFFUSION_HighRes')
```





### It possible to use the relation between table, use `__` :

`Study.objects.filter(patient__PatientID='')`  This query return all studies of this patient.

'patient' is the name of the table and 'PatientID' an attribute of the patient table.

### If you want to see all series of a patient you just have to add the 'study' in the filter:

`Series.objects.filter(study__patient__PatientID='')`

``if you want to see all results:

`list(Series.objects.filter(study__patient__PatientID='4684913'))`


### it is also possible to make queries like this:


`q=Patient.objects.filter(PatientSex='F')`

`q=Patient.objects.filter(PatientAge='005Y')`

`print(q)` to see the result of these two filters (`list(q)` if there are lots of results)





















