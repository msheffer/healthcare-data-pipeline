Project Overview & Approach

In this assessment, I integrated the Hospital Price Transparency (HPT) and Transparency in Coverage (TiC) datasets using inner join. The merge was done on three keys: Provider EIN (hospital, source_file_name in HPT), Billing Code, and Payer Name (insurance company).

1. Data Cleaning & Integration Strategy

Before the merge I had to clean the HPT data - some of the numbers had letters and other characters such as '-','_'. In this task I used a simple approach of understanding which columns would be the best to merge with the highest similarities. 
Scaling approach: This cannot be done on huge datasets and would require a more sophisticated approach using ML to match strings/codes with confidence thresholds.

2. Addressing the Many-to-Many inflation
   
I used inner join to merge the two datasets as HPT had much more payer options, so I chose the lowest common denominator. The merged dataset is inflated as it includes many-to-many relationship, since each dataset had multiple entries per code/place of service. It is demonstrated in the 43239 Endoscopy example, where some of the charges were institutional billing such as the facility and equipment) and some of the charges were made for the professional billing (physician time). 
Scaling approach: In huge datasets, one would need to determine which rows can be safely removed as duplicated entries, using additional data such as hospital settings (e.g., 'inpatient', 'outpatient'), billing class (e.g., 'institutional', 'professional'), place of service codes and also state related codes. 

3. Rate Discrepancies
   
In the example of the DRG 872 (which is actually listed under The Mount Sinai Hospital and not under Montefiore Medical Center as suggested in the text) we see a discrepancy between the hospital  and payer rates. Since hospitals include the cost of the full stay, including the extra charges that the insurance companies cannot predict in advance. To better understand rate discrepancies, I added two columns describing the delta between hospital rate and payer rate, and the percentage of the delta compared with the hospital rate, to assess the size of the deviation. 

