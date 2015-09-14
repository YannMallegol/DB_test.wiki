I have selected these files in order to test queries:

0004-1.3.12.2.1107.5.2.32.35235.2010060312484976777170698.dcm      0137-1.3.12.2.1107.5.2.32.35115.2015030713550491430880042.dcm  
0005-1.3.12.2.1107.5.2.32.35115.2015073015252286733198154.dcm      0144-1.3.12.2.1107.5.2.32.35115.2015030713550518677580057.dcm  
0015-1.3.12.2.1107.5.2.32.35235.2010060312502128586273910.dcm      0147-1.3.12.2.1107.5.2.32.35235.2010060312431533966169100.dcm  
0039-1.3.12.2.1107.5.2.32.35235.2010060312534096857380918.dcm      0161-1.3.12.2.1107.5.2.32.35235.2010060312431581883969126.dcm  
0041-1.3.12.2.1107.5.2.32.35115.2015073015252598118898370.dcm      0176-1.3.12.2.1107.5.2.32.35115.2015030713550659089380153.dcm  
0048-1.3.12.2.1107.5.2.32.35115.2015073015252658626798412.dcm      0176-1.3.12.2.1107.5.2.32.35235.2010060312431641036069156.dcm  
0052-1.3.12.2.1107.5.2.32.35201.30000014072922223707100169607.dcm                                             
0076-1.2.840.113619.2.135.2025.2078900.5939.1097298450.587.dcm     
0108-1.3.12.2.1107.5.2.32.35201.30000014072922223707100169663.dcm




### # Test 1 : Try to recover a PatientID whith a PatientName = 'jm'
We have to see '888'

In the shell:

In [1]: from polls.models import Patient, Study, Series, MR_Params, US_Params, Review

In [2]: Patient.objects.filter(PatientName='jm')
Out[2]: [<Patient: 888>]


Test 1 : OK


### Test 2 : Try to recover all patients who have PatientSex='M'.
There is just PatientID 888 among 4 Patients who has no information about PatientSex.

In [3]: Patient.objects.filter(PatientSex='M')
Out[3]: [<Patient: dfbd6f118c17603317e61815ef94847c>, <Patient: JW_Test>, <Patient: 4414962>, <Patient: SAX_CBTNT_23>]

Test 2 : OK


### Test 3 : Try to recover all Studies of a Patient who has PatientID='4414962'
We have to see the StudyDescription='MR-Brain w/o Contrast'because there is just one Study for this patient in the .dcm files.

In [12]: Study.objects.filter(patient__PatientID='4414962')
Out[12]: [<Study: MR-Brain w/o Contrast>]

Test 3 : OK


### Test 4: Try to recover all Series of a patient who has PatientID='4414962'
We have to see 'MPRAGE_p2_1mm_iso (do reformats)' and 'Series: DIFFUSION_HighRes'

In [13]: Series.objects.filter(study__patient__PatientID='4414962')
Out[13]: [<Series: MPRAGE_p2_1mm_iso (do reformats)>, <Series: DIFFUSION_HighRes>]


Test 4 : OK


### Test 5 : try to recover all Series which Modality='MR' and SeriesNumber=39
We have to see: Series: 'T2_SPACE_1.0_iso'


In [16]: Series.objects.filter(Modality='MR',SeriesNumber=39)
Out[16]: [<Series: T2_SPACE_1.0_iso>]

Test 5 : OK


### Test 6 : try to recover patients that he has 20<PatientAge<30.
We have to see 'JW_Test' and 'SAX_CBTNT_23'.


### Test 7 : try to recover all the Series that contains 'DIFFUSION'

In [16]: Series.objects.filter(SeriesDescription__icontains="DIFFUSION")
Out[16]: [<Series: DIFFUSION_HighRes_FA>, <Series: DIFFUSION_HighRes>] 

test 7 : OK





For more information about queries : https://docs.djangoproject.com/en/1.8/topics/db/queries/








