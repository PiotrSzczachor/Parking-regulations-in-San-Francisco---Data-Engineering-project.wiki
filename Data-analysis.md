# General information:
This dataset describes parking regulations by blockface for the City of San Francisco. 
It includes the following regulations: 
Residential Parking Permits, Time limits, Government Permit, No overnight, Oversized Vehicle.

# First point

    - ID                  description: indetifier
    - AGENCY              description: the agency for which the government permit is allowed on specific blockface
    - REGULATION          description: primary parking regulation applied to that blockface
    - DAYS                description: days for which regulation is in effect
    - HOURS               description: hours for which regulation is in effect
    - HRS_BEGIN           description: starting hour for which regulation is in effect
    - HRS_END             description: final hour for which regulation is in effect
    - REGDETAIL           description: details of regulation
    - MODIFIED            description: -
    - EDITOR              description: name of regulation's editor
    - RPPAREA1            description: names of areas for Residential Parking Permit Area A1
    - RPPAREA2            description: names of areas for Residential Parking Permit Area A2
    - RPPAREA3            description: names of areas for Residential Parking Permit Area A3
    - FID_100             description: -
    - LENGTH_FT           description: length of blockface in foot
    - CONFLICT            description: -
    - ENACTED             description: month and year of MTA (Metropolitan Transportation Authority) Board resolution passed
    - CREATED_US          description: username of user who was created
    - CREATED_DA          description: date with time when user was created
    - LAST_EDITE          description: username of user who was last edited user
    - LAST_EDI_1          description: date with time when last user was eddited
    - HRLIMIT             description: limit of hours
    - CREATED USER        description: username of user who was created
    - CREATED_DATE        description: date with time when user was created
    - LAST_EDITED_USER    description: username of user who was last edited user
    - LAST_EDITED_DATE    description: date with time when last user was eddited
    - RPP_SYM             description: -
    - MTAB_DATE           description: MTAB is Municipal Transportation Agency's Boards, but not sure what is this date of 
    - MTAB_MOTION         description: -
    - MTAB_RESO_TEXT      description: general description of specific regulation 
    - SYM_RPP2            description: -
    - GLOBALID            description: -
    - EXCEPTIONS          description: situation when parking regulation is not applied  
    - FROM_TIME           description: starting hour (of ticket maybe)
    - T0_TIME             description: final hour (of ticket maybe)
    - shape               description: multilinestring is a collection of linestrings which denote area borders (linestring is a collection of points that are strung together into one geometric object)

# Second point 

    - This dataset contains 7747 rows and 36 columns.
    - Our data is not complete. 
    - Most of columns have some missing values. 
    - There are two colums which don't have any null values:
        - LAST_EDITED_USER
        - LAST_EDITED_DATE
    - There is one column which contains only null values:
        - GLOBALID

# Third point

    - ID                type: float
    - AGENCY            type: string 
    - REGULATION        type: text
    - DAYS              type: string
    - HOURS             type: text
    - HRS_BEGIN         type: float
    - HRS_END           type: float
    - REGDETAILS        type: text
    - MODIFIED          type: float
    - EDITOR            type: text
    - RPPAREA1          type: string
    - RPPAREA2          type: string
    - RPPAREA3          type: string
    - FID_100           type: float
    - LENGTH_FT         type: float
    - CONFLICT          type: float
    - ENACTED           type: text
    - CREATED_US:       type: text
    - CREATED_DA        type: float64
    - LAST_EDITE        type: text & dates
    - LAST_EDI_1        type: float64
    - HRLIMIT           type: float64
    - CREATED USER      type: text
    - CREATED_DATE      type: float64
    - LAST_EDITED_USER  type: text
    - LAST_EDITED_DATE  type: int64
    - RPP_SYM           type: text
    - MTAB_DATE         type: float64
    - MTAB_MOTION       type: text (numbers with '-' delimiter)
    - MTAB_RESO_TEXT    type: text
    - SYM_RPP2          type: text
    - GLOBALID          type: float64
    - EXCEPTIONS        type: text
    - FROM_TIME         type: text
    - T0_TIME           type: text
    - shape             type: text (text with coordinates)

# Below you can find a code which helped us analyze this dataset:


```python
import pandas as pd
data = pd.read_csv("Parking_regulations__except_non-metered_color_curb_.csv")
```


```python
data.info()
```

    <class 'pandas.core.frame.DataFrame'>
    RangeIndex: 7747 entries, 0 to 7746
    Data columns (total 36 columns):
     #   Column            Non-Null Count  Dtype  
    ---  ------            --------------  -----  
     0   ID                7449 non-null   float64
     1   AGENCY            97 non-null     object 
     2   REGULATION        7726 non-null   object 
     3   DAYS              7459 non-null   object 
     4   HOURS             7539 non-null   object 
     5   HRS_BEGIN         7640 non-null   float64
     6   HRS_END           7640 non-null   float64
     7   REGDETAILS        919 non-null    object 
     8   MODIFIED          1444 non-null   float64
     9   EDITOR            1325 non-null   object 
     10  RPPAREA1          6438 non-null   object 
     11  RPPAREA2          624 non-null    object 
     12  RPPAREA3          41 non-null     object 
     13  FID_100           7309 non-null   float64
     14  LENGTH_FT         7446 non-null   float64
     15  CONFLICT          7424 non-null   float64
     16  ENACTED           752 non-null    object 
     17  CREATED_US        28 non-null     object 
     18  CREATED_DA        28 non-null     float64
     19  LAST_EDITE        1040 non-null   object 
     20  LAST_EDI_1        1041 non-null   float64
     21  HRLIMIT           7477 non-null   float64
     22  CREATED_USER      578 non-null    object 
     23  CREATED_DATE      578 non-null    float64
     24  LAST_EDITED_USER  7747 non-null   object 
     25  LAST_EDITED_DATE  7747 non-null   int64  
     26  RPP_SYM           6415 non-null   object 
     27  MTAB_DATE         333 non-null    float64
     28  MTAB_MOTION       423 non-null    object 
     29  MTAB_RESO_TEXT    278 non-null    object 
     30  SYM_RPP2          6424 non-null   object 
     31  GLOBALID          0 non-null      float64
     32  EXCEPTIONS        7620 non-null   object 
     33  FROM_TIME         7408 non-null   object 
     34  TO_TIME           7408 non-null   object 
     35  shape             7739 non-null   object 
    dtypes: float64(13), int64(1), object(22)
    memory usage: 2.1+ MB
    


```python
for col in data.columns:
    print(col)
```

    ID
    AGENCY
    REGULATION
    DAYS
    HOURS
    HRS_BEGIN
    HRS_END
    REGDETAILS
    MODIFIED
    EDITOR
    RPPAREA1
    RPPAREA2
    RPPAREA3
    FID_100
    LENGTH_FT
    CONFLICT
    ENACTED
    CREATED_US
    CREATED_DA
    LAST_EDITE
    LAST_EDI_1
    HRLIMIT
    CREATED_USER
    CREATED_DATE
    LAST_EDITED_USER
    LAST_EDITED_DATE
    RPP_SYM
    MTAB_DATE
    MTAB_MOTION
    MTAB_RESO_TEXT
    SYM_RPP2
    GLOBALID
    EXCEPTIONS
    FROM_TIME
    TO_TIME
    shape
    


```python
data.describe()
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>ID</th>
      <th>HRS_BEGIN</th>
      <th>HRS_END</th>
      <th>MODIFIED</th>
      <th>FID_100</th>
      <th>LENGTH_FT</th>
      <th>CONFLICT</th>
      <th>CREATED_DA</th>
      <th>LAST_EDI_1</th>
      <th>HRLIMIT</th>
      <th>CREATED_DATE</th>
      <th>LAST_EDITED_DATE</th>
      <th>MTAB_DATE</th>
      <th>GLOBALID</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>count</th>
      <td>7449.0</td>
      <td>7640.000000</td>
      <td>7640.000000</td>
      <td>1.444000e+03</td>
      <td>7309.000000</td>
      <td>7446.000000</td>
      <td>7424.000000</td>
      <td>2.800000e+01</td>
      <td>1.041000e+03</td>
      <td>7477.000000</td>
      <td>5.780000e+02</td>
      <td>7.747000e+03</td>
      <td>3.330000e+02</td>
      <td>0.0</td>
    </tr>
    <tr>
      <th>mean</th>
      <td>0.0</td>
      <td>907.562827</td>
      <td>1735.510471</td>
      <td>1.990192e+13</td>
      <td>5752.877001</td>
      <td>319.738652</td>
      <td>0.114494</td>
      <td>2.017686e+13</td>
      <td>2.015160e+13</td>
      <td>1.912643</td>
      <td>2.018041e+13</td>
      <td>2.017168e+13</td>
      <td>2.017747e+13</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>std</th>
      <td>0.0</td>
      <td>434.533998</td>
      <td>442.595406</td>
      <td>5.913387e+11</td>
      <td>2717.413976</td>
      <td>233.771782</td>
      <td>0.428143</td>
      <td>9.457505e+09</td>
      <td>3.672588e+09</td>
      <td>0.819438</td>
      <td>1.377701e+10</td>
      <td>5.983588e+09</td>
      <td>1.155674e+10</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>min</th>
      <td>0.0</td>
      <td>0.000000</td>
      <td>0.000000</td>
      <td>1.015010e+13</td>
      <td>0.000000</td>
      <td>0.000000</td>
      <td>0.000000</td>
      <td>2.015112e+13</td>
      <td>2.015092e+13</td>
      <td>0.000000</td>
      <td>2.016011e+13</td>
      <td>2.016091e+13</td>
      <td>2.016091e+13</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>25%</th>
      <td>0.0</td>
      <td>800.000000</td>
      <td>1800.000000</td>
      <td>2.015010e+13</td>
      <td>4286.000000</td>
      <td>193.000000</td>
      <td>0.000000</td>
      <td>2.017092e+13</td>
      <td>2.015092e+13</td>
      <td>2.000000</td>
      <td>2.017022e+13</td>
      <td>2.017051e+13</td>
      <td>2.017100e+13</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>50%</th>
      <td>0.0</td>
      <td>800.000000</td>
      <td>1800.000000</td>
      <td>2.015011e+13</td>
      <td>6125.000000</td>
      <td>268.000000</td>
      <td>0.000000</td>
      <td>2.017092e+13</td>
      <td>2.015092e+13</td>
      <td>2.000000</td>
      <td>2.018010e+13</td>
      <td>2.017051e+13</td>
      <td>2.017111e+13</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>75%</th>
      <td>0.0</td>
      <td>800.000000</td>
      <td>2000.000000</td>
      <td>2.015032e+13</td>
      <td>7949.000000</td>
      <td>411.000000</td>
      <td>0.000000</td>
      <td>2.018052e+13</td>
      <td>2.015092e+13</td>
      <td>2.000000</td>
      <td>2.019100e+13</td>
      <td>2.017051e+13</td>
      <td>2.018042e+13</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>max</th>
      <td>0.0</td>
      <td>2400.000000</td>
      <td>2400.000000</td>
      <td>2.019090e+13</td>
      <td>9748.000000</td>
      <td>10367.000000</td>
      <td>3.000000</td>
      <td>2.019082e+13</td>
      <td>2.019082e+13</td>
      <td>12.000000</td>
      <td>2.022042e+13</td>
      <td>2.022042e+13</td>
      <td>2.021041e+13</td>
      <td>NaN</td>
    </tr>
  </tbody>
</table>
</div>




```python
data.dtypes
```




    ID                  float64
    AGENCY               object
    REGULATION           object
    DAYS                 object
    HOURS                object
    HRS_BEGIN           float64
    HRS_END             float64
    REGDETAILS           object
    MODIFIED            float64
    EDITOR               object
    RPPAREA1             object
    RPPAREA2             object
    RPPAREA3             object
    FID_100             float64
    LENGTH_FT           float64
    CONFLICT            float64
    ENACTED              object
    CREATED_US           object
    CREATED_DA          float64
    LAST_EDITE           object
    LAST_EDI_1          float64
    HRLIMIT             float64
    CREATED_USER         object
    CREATED_DATE        float64
    LAST_EDITED_USER     object
    LAST_EDITED_DATE      int64
    RPP_SYM              object
    MTAB_DATE           float64
    MTAB_MOTION          object
    MTAB_RESO_TEXT       object
    SYM_RPP2             object
    GLOBALID            float64
    EXCEPTIONS           object
    FROM_TIME            object
    TO_TIME              object
    shape                object
    dtype: object




```python
data.head()
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>ID</th>
      <th>AGENCY</th>
      <th>REGULATION</th>
      <th>DAYS</th>
      <th>HOURS</th>
      <th>HRS_BEGIN</th>
      <th>HRS_END</th>
      <th>REGDETAILS</th>
      <th>MODIFIED</th>
      <th>EDITOR</th>
      <th>...</th>
      <th>RPP_SYM</th>
      <th>MTAB_DATE</th>
      <th>MTAB_MOTION</th>
      <th>MTAB_RESO_TEXT</th>
      <th>SYM_RPP2</th>
      <th>GLOBALID</th>
      <th>EXCEPTIONS</th>
      <th>FROM_TIME</th>
      <th>TO_TIME</th>
      <th>shape</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>NaN</td>
      <td>NaN</td>
      <td>Time limited</td>
      <td>M-Sa</td>
      <td>700-1800</td>
      <td>700.0</td>
      <td>1800.0</td>
      <td>16-132</td>
      <td>2.016101e+13</td>
      <td>Arty Zhang</td>
      <td>...</td>
      <td>NaN</td>
      <td>2.016092e+13</td>
      <td>NaN</td>
      <td>U. ESTABLISH – UNMETERED GENERAL PARKING, 1 HO...</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>None. Regulation applies to all vehicles.</td>
      <td>7am</td>
      <td>6pm</td>
      <td>MULTILINESTRING ((-122.49074 37.74207, -122.49...</td>
    </tr>
    <tr>
      <th>1</th>
      <td>NaN</td>
      <td>NaN</td>
      <td>Time limited</td>
      <td>M-F</td>
      <td>900-1800</td>
      <td>900.0</td>
      <td>1800.0</td>
      <td>NaN</td>
      <td>2.019082e+13</td>
      <td>GCHAN</td>
      <td>...</td>
      <td>NaN</td>
      <td>2.019012e+13</td>
      <td>190115-02</td>
      <td>ESTABLISH – 4-HOUR PARKING, 9 AM TO 6 PM, MOND...</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>None. Regulation applies to all vehicles.</td>
      <td>9am</td>
      <td>6pm</td>
      <td>MULTILINESTRING ((-122.38895 37.742348, -122.3...</td>
    </tr>
    <tr>
      <th>2</th>
      <td>NaN</td>
      <td>NaN</td>
      <td>Time limited</td>
      <td>M-F</td>
      <td>900-1800</td>
      <td>900.0</td>
      <td>1800.0</td>
      <td>NaN</td>
      <td>2.019082e+13</td>
      <td>GCHAN</td>
      <td>...</td>
      <td>NaN</td>
      <td>2.019012e+13</td>
      <td>190115-02</td>
      <td>ESTABLISH – 4-HOUR PARKING, 9 AM TO 6 PM, MOND...</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>None. Regulation applies to all vehicles.</td>
      <td>9am</td>
      <td>6pm</td>
      <td>MULTILINESTRING ((-122.38897 37.742317, -122.3...</td>
    </tr>
    <tr>
      <th>3</th>
      <td>NaN</td>
      <td>NaN</td>
      <td>Time limited</td>
      <td>M-F</td>
      <td>900-1800</td>
      <td>900.0</td>
      <td>1800.0</td>
      <td>NaN</td>
      <td>2.019082e+13</td>
      <td>GCHAN</td>
      <td>...</td>
      <td>NaN</td>
      <td>2.019012e+13</td>
      <td>190115-02</td>
      <td>ESTABLISH – 4-HOUR PARKING, 9 AM TO 6 PM, MOND...</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>None. Regulation applies to all vehicles.</td>
      <td>9am</td>
      <td>6pm</td>
      <td>MULTILINESTRING ((-122.388504 37.74297, -122.3...</td>
    </tr>
    <tr>
      <th>4</th>
      <td>NaN</td>
      <td>NaN</td>
      <td>No parking any time</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>Streetview verified November 2016</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>...</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>None. Regulation applies to all vehicles.</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>MULTILINESTRING ((-122.38898 37.764225, -122.3...</td>
    </tr>
  </tbody>
</table>
<p>5 rows × 36 columns</p>
</div>




```python
object_type_cols = [col for col in data.columns if pd.Series(data[col]).dtype == 'O']
for val in object_type_cols:
    print(val)
```

    AGENCY
    REGULATION
    DAYS
    HOURS
    REGDETAILS
    EDITOR
    RPPAREA1
    RPPAREA2
    RPPAREA3
    ENACTED
    CREATED_US
    LAST_EDITE
    CREATED_USER
    LAST_EDITED_USER
    RPP_SYM
    MTAB_MOTION
    MTAB_RESO_TEXT
    SYM_RPP2
    EXCEPTIONS
    FROM_TIME
    TO_TIME
    shape
    


```python
columns_values = []
for feature in object_type_cols:
    column = [val for val in data[feature] if not pd.isnull(val)]
    column = list(set(column))
    columns_values.append(column)
dictionary = {}
index = 0
for feature in object_type_cols:
    dictionary[feature] = columns_values[index]
    index += 1
```


```python
dictionary["AGENCY"]
```




    ['SFGH',
     'DA',
     'Marshall',
     'Customs',
     'DEA',
     'CAO',
     'Emergency',
     'SFMTA',
     'DPH',
     'CCSF',
     'Sheriff',
     'SFPD',
     'Cable Car',
     'Federal',
     'City Hall',
     'Correctio']




```python
dictionary["REGULATION"]
```




    ['No Stopping',
     'Time Limited',
     'No parking any time',
     'Paid + Permit',
     'Time limited',
     'Time LImited',
     'No oversized vehicles',
     'No overnight parking',
     'No Oversized Vehicles',
     'No Parking Anytime',
     'Government permit',
     'Government Permit',
     'Limited No Parking']




```python
dictionary["DAYS"]
```




    ['M-F', 'M-Su', 'M-Sa', 'M-SU', 'M, TH', 'M-S', 'Sa', 'm-f', 'M-Sat']




```python
dictionary["HOURS"]
```




    ['700-1900',
     '800-2300',
     '700-1600',
     '1330-2230',
     '700-1500',
     '900-1800',
     '700-2200',
     '1100-2000',
     '800 - 2000',
     '1800-2300',
     '1130-2030',
     '900-2000',
     '0-0',
     '800-2000',
     '900-2100',
     '700-1200',
     '900-1900',
     '700-2030',
     '1230-2130',
     '300-600',
     '1000-1900',
     '900-1600',
     '700-2100',
     '900-2200',
     '1800-600',
     '600-1900',
     '800-1700',
     '0800-2200',
     '2400-600',
     '1300-2200',
     '930-1830',
     '2200-600',
     '600-1000',
     '-',
     '0-2400',
     '2400-400',
     '800-1600',
     '800 - 1800',
     '1200-2100',
     '700-1800',
     '1500-1900',
     '800-2200',
     '800-1500',
     '1600-2000',
     '700-1400',
     '700-1700',
     '1030-1930',
     '800-1800',
     '800-1900',
     '1600-2200',
     '800-2100',
     '900-1700']




```python
dictionary["REGDETAILS"]
```




    ['Streetview verified - June 2015',
     '09-019',
     'Updated with Resolution 180206-018. Still, original legislation encompasses more and is unknown.',
     '10-017',
     'Under construction Streetview verified November 2016',
     'Streetview enabled November 2016',
     'No parking vehicles over 6 feet high',
     '8th/Folsom far side boarding island',
     'Part of a series of regs from the same resolution item Y. ESTABLISH – TOW-AWAY NO STOPPING, 12:01 AM',
     '04-040',
     'Commuter Shuttle Zone only for specified times.',
     'No Parking Vehicles Over 6 Feet High',
     'There is also a Monday-Friday regulation with different hours.',
     '11-117',
     '10-035',
     '4 Hour Time Limit',
     'C. ESTABLISH – 4 HOUR TIME LIMIT, 8 AM TO 8 PM, EVERYDAY',
     'removes one non-compliant blue zone and one Area Y RPP parking space',
     'Metered. Also is active for special event Sundays',
     'Previously Motion Num 11-117',
     'MON - SAT: 8AM - 4PM, 6PM - 9PM',
     '4 Hour Parking Monday - Saturday 8AM to 6PM',
     '12-016',
     'MON - SAT: 8AM - 3PM, 6PM - 9PM',
     'No parking vehicles greater than 6 feet high',
     '10-128',
     'Shared with part time bus zone, M-F, 3-7pm',
     'Z. ESTABLISH – 4-HOUR TIME LIMIT, 9 AM TO 5 PM, MONDAY THROUGH FRIDAY – Barneveld Avenue, both sides',
     'Shared with part time commercial loading zone, 7am-3pm.',
     'test_buffer',
     'NO PARKING VEHICLES OVER 22 FEET LONG OR SEVEN FEET',
     'No Parking Vehicles Over 6 Feet High (Streetview July 2017)',
     '4 Hour Parking 8AM - 6PM',
     '12-151',
     'There is also a Saturday regulation with different hours.',
     'Streetview verified - December 2014',
     'ESTABLISH –NO PARKING VEHICLES OVER 22 FEET LONG OR SEVEN FEET HIGH, MIDNIGHT TO 6 AM, DAILY',
     '9th/Folsom far side boarding island',
     '7th/Folsom far side boarding island',
     'Oversized vehicles and trailers are those longer than 22 feet or taller than 7 feet',
     'Should the overlapping RPP regulation deleted?',
     'This is the 6am-10am regulation portion. It is also commuter shuttle only from 4pm-10pm.',
     'Streetview Verified - June 2015',
     'Previously listed as Time limited - Streetview verified December 2014 (RPP)',
     'WAS WITHOUT TIME REGULATION, BUT UPDATED 170606-067 RESOLUTION MIGHT HAVE ALTERED WHOLE BLOCK.',
     '03-002',
     'WAS WITHOUT TIME REGULATION, BUT UPDATED 180206-018 RESOLUTION MIGHT HAVE ALTERED WHOLE BLOCK.',
     'No time limited - streetview verified June 2015',
     'Regulation is due to the DPW Pit Stop program (https://sfpublicworks.wixsite.com/pitstop)',
     '08-055',
     '11th/Folsom far side boarding island',
     '4-Hour TIme limit',
     'Streetview verified - March 2018',
     '13-063',
     'MON - FRI: 8AM - 6PM; SAT: 5PM - 6PM',
     'Possibly prohibiting curbside parking due to Folsom construction or b/c new parking protected bike l',
     "Placement doesn't fully make sense, but is according to resolution description.",
     'Fire Lane, No Parking Anytime',
     'Previously 900-1800 on 5/3/2016',
     'Limited except for vehicles displaying Portuguese Consulate permit',
     'MON - SAT: 8AM - 3PM, 7PM - 10PM',
     'MM. ESTABLISH – 4-HOUR TIME LIMIT, 8 AM TO 6 PM, EXCEPT SUNDAYS',
     '09-083',
     '16-132',
     '12-124',
     '16-132. Updated w RESOLUTION 170620-076 G. ESTABLISH – 1-HOUR TIME LIMIT, 7 AM TO 6 PM MONDAY THR',
     'MON - FRI: 8AM - 11PM; SAT: 5PM - 11PM',
     '08-183',
     'Shortened in edit pursuant to 170606-067 MOTION CC.',
     'Y. ESTABLISH – TOW-AWAY NO STOPPING, 12:01 AM',
     '6th/Folsom far side boarding island',
     '05-058',
     'This is the 4pm-10pm regulation portion. It is also commuter shuttle only from 6am-10am.',
     'Streetview verified November 2016',
     '4 Hour Parking 8AM 6PM except Sunday',
     '12-067',
     'SFMTA-ISSUED PERMIT PARKING ONLY - Elm Street, assumed west of Polk Street',
     '12-119',
     '10-071',
     'Streetview verified - July 2015',
     'Tow Away No Stopping Anytime 9AM to 4PM',
     'No parking anytime',
     'Monday through Friday, except vehicles with an area N permit']




```python
dictionary["EDITOR"]
```




    ['Joel Mandella',
     'Raynell Cooper',
     'Mark C. Dreger',
     'JMANDELLA',
     'Becca Homa',
     'Steph A. Nelson',
     'Arty Zhang',
     'GCHAN']




```python
dictionary["RPPAREA1"]
```




    ['E',
     'Q',
     'CC',
     'A',
     'P',
     'L',
     'J',
     'F',
     'N',
     'Y',
     'G',
     'S',
     'EE',
     'H',
     'X',
     'T',
     'Z',
     'O',
     'K',
     'M',
     'B',
     'D',
     'W',
     'DD',
     'AA',
     'U',
     'C',
     'V',
     '0',
     'BB',
     'I',
     'R']




```python
dictionary["RPPAREA2"]
```




    ['X', 'T', 'C', 'Q', 'BB', 'CC', 'Z', 'I', 'K', 'G', 'M', 'S', 'W', 'N', 'R']




```python
dictionary["RPPAREA3"]
```




    ['G', 'M', 'K']




```python
dictionary["ENACTED"]
```




    ['3/20/2018',
     '9/6/2011',
     '4/1/2008',
     '6/6/2017',
     '1/5/2016',
     '10/4/2016',
     '7/19/2016',
     '2/3/2009',
     '1/7/2003',
     'March 2014',
     '6/28/2016',
     '4/5/2016',
     '4/6/2004',
     '6/20/2017',
     '1/15/2019',
     '2/7/2012',
     '11/1/2016',
     '10/16/2012',
     '11/18/2008',
     '6/1/2010',
     '12/4/2012',
     '11/2015',
     '11/6/2018',
     '9/6/2016',
     '4/19/2005',
     'May 2013',
     '6/7/2016',
     '9/18/2012',
     'April 2017',
     '2/2/2016',
     '1/29/2010',
     '4/17/2018',
     '3/30/2010',
     'unknown',
     '6/4/2013',
     '10/19/2010',
     '6/2/2009',
     '12/1/15',
     '5/17/2016',
     '9/20/2016',
     '4/52016',
     '5/15/2012']




```python
dictionary["CREATED_US"]
```




    ['JMANDELLA', 'MDREGER', 'Becca Homa', 'B Homa', 'BHoma', 'GCHAN']




```python
dictionary["LAST_EDITE"]
```




    ['3/20/2018',
     '11/12/2015',
     'JMANDELLA',
     '8/21/19',
     'MDREGER',
     '10/20/2015',
     'GCHAN',
     'mta']




```python
dictionary["CREATED_USER"]
```




    ['AZHANG',
     'BHOMA',
     'AZHANG_INTERN',
     'JMANDELLA',
     'RAYNELLCOOPER',
     'MDREGER',
     'JOELMANDELLA',
     'TMINICUCCI',
     'GCHAN']




```python
dictionary["LAST_EDITED_USER"]
```




    ['BHOMA',
     'JMANDELLA',
     'RAYNELLCOOPER',
     'MTA',
     'MDREGER',
     'JOELMANDELLA',
     'TMINICUCCI',
     'GCHAN']




```python
dictionary["RPP_SYM"]
```




    ['lapis lazuli, 2.5 pt, dash 1:1, interval 2',
     'malachite green, 2.5 pt, no dash',
     'black, 2.0 pt, no dash',
     'black, 2.0 pt, dash 3:1:1:1, interval 2',
     'black, 2.5 pt, dash 1:1, interval 2',
     'seville orange, 2.5 pt, no dash',
     'poinsettia red, 2.5 pt, no dash',
     'seville orange, 2.5 pt, dash 3:1, interval 2',
     'lapis lazuli, 2.5 pt, dash 3:1, interval 2',
     'black, 2.5 pt, no dash',
     'lapis lazuli, 2.5 pt, dash 3:1:1:1, interval 2',
     'poinsettia red, 2.0 pt, no dash',
     'anemone violet, 2.0 pt, dash 3:1, interval 2',
     'malachite green, 2.5 pt, dash 1:1, interval 2',
     'poinsettia red, 2.5 pt, dash 3:1:1:1, interval 2',
     'seville orange, 2.0 pt, no dash',
     'black, 2.5 pt, dash 3:1, interval 2',
     'malachite green, 2.0 pt, no dash',
     'anemone violet, 2.5 pt, no dash',
     'anemone violet, 2.5 pt, dash 3:1:1:1, interval 2',
     'poinsettia red, 2.5 pt, dash 1:1, interval 2',
     'lapis lazuli, 2.5 pt, no dash',
     'leaf green, 2.0 pt, no dash',
     'leaf green, 2.5 pt, no dash',
     'leaf green, 2.5 pt, dash 1:1, interval 2',
     'black, 2.5 pt, dash 3:1:1:1, interval 2',
     'anemone violet, 2.0 pt, dash 3:1:1:1, interval 2']




```python
dictionary["MTAB_MOTION"]
```




    ['190115-02',
     '170815-102',
     '16-135',
     '08-183',
     '08-055',
     '171107-140',
     '12-016',
     '180717-097',
     '170905-108',
     '10-128',
     '180220-028',
     '09-019',
     '171107-138',
     '171003-122',
     '190716-086',
     '170620-076',
     '13-063',
     '171017-132',
     '12-151',
     '10-017',
     '180515-077',
     '05-058',
     '16-002',
     '200107-3',
     '16-036',
     '170606-067',
     '180206-017',
     '170103-001',
     '12-067',
     '180116-010',
     '170516-060',
     '180320-043',
     '171205-156',
     '171107-141',
     '170919-116',
     '09-083',
     '04-040',
     '10-071',
     '180206-018',
     '12-119',
     '190305-026',
     '12-124',
     '16-060',
     '180116-009',
     '180417-060',
     '170404-037',
     '171107-142',
     '171205-152',
     '171205-153',
     '11-117',
     '200721-065',
     '16-115',
     '16.140',
     '16-016',
     '171205-154',
     '171107-143',
     '03-002',
     '171107-139',
     '10-035',
     '171205-160',
     '171017-127',
     '210406-041',
     '171107-137',
     '190402-036',
     '180116-002',
     '171205-162',
     '181016-134',
     '170606-068',
     '16-068',
     '180116-003',
     '171205-155',
     '171017-131']




```python
dictionary["MTAB_RESO_TEXT"]
```




    ['K. ESTABLISH – TOW-AWAY NO STOPPING ANYTIME − Channel Street, north side, from Carolina Street to 7th Street',
     'G. ESTABLISH – TOW AWAY, NO PARKING, 11:30 A.M. TO 8:30 P.M., MONDAY TO FRIDAY, EXCEPT SF PUBLIC WORKS VEHICLES – Mission Street, west side, from 23 feet to 41 feet south of Sycamore Street.',
     'U. ESTABLISH – UNMETERED GENERAL PARKING, 1 HOUR TIME LIMIT, 7 AM TO 6 PM MONDAY THROUGH SATURDAY | 29th Avenue, west side, from Taraval Street to 60 feet northerly',
     'ESTABLISH – 2-HOUR PARKING, 8 AM TO 6 PM, MONDAY THROUGH FRIDAY, EXCEPT VEHICLES WITH AREA J PERMITS – 17th Street, both sides, between Clayton Street and Belvedere Street.',
     'A. ESTABLISH – TOW-AWAY, NO STOPPING ANYTIME EXCEPT CITY-OWNED MARKED SAN FRANCISCO POLICE DEPARTMENT VEHICLES – Fillmore Street, east side, from 69 feet to 151 feet south of Turk Street, and Fillmore Street, west side, from 71 feet to 169 feet south of Turk Street, except for City-owned SFPD vehicles displaying a permit issued by the SFMTA;',
     'U. ESTABLISH – UNMETERED GENERAL PARKING, 1 HOUR TIME LIMIT, 7 AM TO 6 PM MONDAY THROUGH SATURDAY |  33rd Avenue, west side, from Taraval Street to 80 feet northerly',
     'ESTABLISH – 4-HOUR PARKING, 9 AM TO 6 PM, MONDAY THROUGH FRIDAY – Fairfax Avenue, both sides, from Phelps Street to 3rd Street',
     'E. ESTABLISH – TOW-AWAY NO PARKING ANYTIME - Folsom Street, north side, from 10th Street to 27 feet westerly, Folsom Street, south side, from 11th Street to 5 feet easterly, Folsom Street, south side, from 48 feet to 69 feet east of 11th Street, Folsom Street, south side, from Juniper Street to 88 feet westerly, Folsom Street, north side, from Dore Street to 26 feet westerly, Folsom Street, south side, from 10th Street to 39 feet easterly, Folsom Street, south side, from 50 feet to 81 feet east',
     'I. ESTABLISH – NO PARKING ANYTIME − Carroll Avenue, north side, from 295 feet to 338 feet west of Third Street; and Carroll Avenue, north side, from 490 feet to 533 feet west of Third Street.',
     'G. ESTABLISH – RESIDENTIAL PERMIT PARKING AREA Q, 2-HOUR PARKING, 8AM TO 6 PM, MONDAY THROUGH FRIDAY, EXCEPT VEHICLES WITH AREA Q PERMITS − Page Street, both sides, between Baker Street and Lyon Street.',
     'DD. ESTABLISH – SIDEWALK WIDENING AND ESTABLISH – NO STOPPING ANYTIME – Clay Street, north side, from Webster Street to 32 feet westerly; Webster Street, west side, from Clay Street to 22 feet southerly; Webster Street, east side, from 20 feet south of Clay Street to 50 feet northerly; and Webster Street, west side, from Clay Street to 20 feet northerly.',
     'G. ESTABLISH – NO PARKING ANYTIME − ESTABLISH – SIDEWALK WIDENING − Indiana Street, west side, at 20th Street; Indiana Street, west side, from 250 to 335 feet south of 20th Street; and Indiana Street, west side, from 495 to 535 feet south of 20th Street',
     'M. ESTABLISH – NO PARKING, 12:01 AM to 6 AM, EVERY DAY − Utah Street, both sides, between 15th Street and 16th Street; 15th Street, south side, between Utah Street and San Bruno Avenue; and 15th Street, both sides, between Potrero Avenue and Utah Street.',
     'ESTABLISH – RESIDENTIAL PERMIT PARKING AREA N, 2-HOUR PARKING, 9 AM TO 6 PM, MONDAY THROUGH FRIDAY, EXCEPT VEHICLES WITH AREA N PERMIT –Balboa Street, both sides, between 8th Avenue and 9th Avenue (700 block).',
     '.ESTABLISH – RESIDENTIAL PERMIT PARKING AREA N, 2-HOUR PARKING, 9 AM TO 6 PM, MONDAY THROUGH FRIDAY, EXCEPT VEHICLES WITH AREA N PERMIT –Balboa Street, both sides, between 8th Avenue and 9th Avenue (700 block).',
     'E. ESTABLISH - NO PARKING ANYTIME - Folsom Street, north side, from 12th Street to 80 feet west of 11th Street',
     'ESTABLISH RESIDENTIAL PERMIT PARKING AREA  AA 2-Hour Parking, 8AM TO 6PM, MONDAY THROUGH FRIDAY, EXCEPT VEHICLES WITH AREA  AA PERMIT',
     'U. ESTABLISH – UNMETERED GENERAL PARKING, 1 HOUR TIME LIMIT, 7 AM TO 6 PM MONDAY THROUGH SATURDAY |  31st Avenue, east side, from Taraval Street to 60 feet northerly',
     'O. ESTABLISH – TOW-AWAY, NO STOPPING ANYTIME − Otis Street, west side, from Duboce Avenue to 75 feet northerly',
     'Y. ESTABLISH – TOW-AWAY NO STOPPING, 12:01 AM TO 4 AM, MONDAY AND THURSDAY – Palou Avenue, north side, between Barneveld Avenue and Industrial Street; Dorman Avenue, south side, between Barneveld Avenue and Palou Avenue; and Barneveld Avenue, both sides, between Oakdale Avenue and Industrial Street.',
     'U. ESTABLISH – UNMETERED GENERAL PARKING, 1 HOUR TIME LIMIT, 7 AM TO 6 PM MONDAY THROUGH SATURDAY |  38th Avenue, west side, from 40 feet to 100 feet north of Taraval Street',
     'Z. ESTABLISH – 4-HOUR TIME LIMIT, 9 AM TO 5 PM, MONDAY THROUGH FRIDAY – Barneveld Avenue, both sides, between Oakdale Avenue and Industrial Street.',
     'U. ESTABLISH – UNMETERED GENERAL PARKING, 1 HOUR TIME LIMIT, 7 AM TO 6 PM MONDAY THROUGH SATURDAY |  Taraval Street, south side, from 46th Avenue to 90 feet easterly.',
     'E. ESTABLISH – TOW AWAY, NO PARKING, 11:00 A.M. TO 8:00 P.M., MONDAY TO FRIDAY, EXCEPT SF PUBLIC WORKS VEHICLES – Haight Street, south side, from Buena Vista Avenue West to 40 feet easterly.',
     'A. ESTABLISH - NO STOPPING ANYTIME – Harrison Street, south side, from The Embarcadero to 22 feet westerly; and Harrison Street, north side, from The Embarcadero to 37 feet westerly; and Harrison Street, north side, from Spear Street to 33 feet westerly; and Harrison Street, north side, from Spear Street to 21 feet easterly, and Harrison Street, south side, from Spear Street to 33 feet westerly; and Spear Street, west side, from Harrison Street to 41 feet southerly; and Spear Street, east side,',
     'U. ESTABLISH – UNMETERED GENERAL PARKING, 1 HOUR TIME LIMIT, 7 AM TO 6 PM MONDAY THROUGH SATURDAY |  31st Avenue, west side, from Taraval Street to 100 feet northerly',
     'ESTABLISH – RESIDENTIAL PERMIT PARKING, AREA S, 2- HOUR PARKING, 8 AM TO 9 PM, MONDAY THROUGH FRIDAY, EXCEPT VEHICLES WITH AREA S PERMITS − 22nd Street, both sides, between Castro Street and Diamond Street (3900 block) (signs to be posted from Castro Street west 437 feet up to staircase only',
     'H. ESTABLISH – TOW AWAY, NO PARKING, 9:30 A.M. TO 6:30 P.M., MONDAY TO th FRIDAY, EXCEPT SF PUBLIC WORKS VEHICLES – Natoma Street, south side, from 9 Street to 63 feet easterly.',
     'A. ESTABLISH - TOW-AWAY NO PARKING, PERMITTED COMMUTER SHUTTLE ZONE ONLY, 6 AM TO 10 AM AND 4 PM TO 10 PM, MONDAY THROUGH FRIDAY - Broadway, north side, from 15 to 101 feet west of Front Street and Broadway, south side, from 10 to 94 feet east of Osgood Place',
     'O. ESTABLISH – TOW-AWAY, NO PARKING, 3 AM TO 6 AM, EVERY DAY − Galvez Avenue, north side and south side, between 3rd Street and Newhall Street.',
     '– NO PARKING VEHICLES OVER 22 FEET LONG OR SEVEN FEET',
     'B. ESTABLISH - TOW-AWAY NO PARKING, PERMITTED COMMUTER SHUTTLE ZONE ONLY, 6 AM TO 10 AM, MONDAY THROUGH FRIDAY - Bush Street, south side, from 15 feet to 123.5 feet east of Franklin Street',
     'G. ESTABLISH – RESIDENTIAL PERMIT PARKING AREA Z, 2 HOUR PARKING, 8 AM TO 6 PM, MONDAY THROUGH FRIDAY EXCEPT VEHICLES WITH AREA Z PERMIT – 24 th Street, both sides, between Dolores and Chattanooga streets (3700 block).',
     'U. ESTABLISH – UNMETERED GENERAL PARKING, 1 HOUR TIME LIMIT, 7 AM TO 6 PM MONDAY THROUGH SATURDAY |  41st Avenue, east side, from Taraval Street to 60 feet northerly',
     'F. ESTABLISH – RESIDENTIAL PERMIT PARKING AREA L, 2-HOUR PARKING, 8 AM TO 6 PM, MONDAY THROUGH FRIDAY, EXCEPT VEHICLES WITH AREA L PERMITS − Balboa Street, both sides, between 2nd Avenue and Arguello Street.',
     'ESTABLISH- RESIDENTIAL PARKING PERMIT AREA L, 2 HOUR PARKING, 8 AM TO 6 PM, MONDAY THROUGH FRIDAY , EXCEPT VEHICLES IWTH AREA L PERMIT',
     'G. ESTABLISH – 1-HOUR TIME LIMIT, 7 AM TO 6 PM MONDAY THROUGH SATURDAY – 40th Avenue, west side, from Taraval Street to 60 feet northerly.',
     'U. ESTABLISH – UNMETERED GENERAL PARKING, 1 HOUR TIME LIMIT, 7 AM TO 6 PM MONDAY THROUGH SATURDAY |  32nd Avenue, west side, from Taraval Street to 75 feet northerly',
     'ESTABLISH - RESIDENTIAL PERMIT PARKING AREA S, 2 HOUR PARKING, 8 AM to 9 PM Monday Through Friday, Except Vehicles with Area S Permits',
     'NO PARKING VEHICLES OVER 22 FEET LONG OR SEVEN FEET',
     'LL. ESTABLISH – RESIDENTIAL PERMIT PARKING AREA R, 2-HOUR PARKING, 9 AM TO 6 PM, MONDAY THROUGH SATURDAY, EXCEPT VEHICLES WITH AREA R PERMITS – Birch Street, north side, between Octavia Street and Laguna Street.',
     'A. ESTABLISH – TOW AWAY, NO PARKING, 12:00 P.M. TO 9 P.M., MONDAY TO FRIDAY, EXCEPT SF PUBLIC WORKS VEHICLES – 6th Street, east side, from Jessie Street to 32 feet northerly.',
     'V. ESTABLISH- TOW AWAY NO STOPPING, PART TIME BUS ZONE, 3PM TO 7PM, MONDAY THROUGH FRIDAY METERED YELLOW ZONE, COMMERCIAL LOADING ZONE, 7AM TO 3PM MONDAY THROUGH FRIDAY − 185 Main Street, east side, from 15 feet to 63 feet north of Howard Street',
     'BB. ESTABLISH – PERMIT PARKING, AT ALL TIMES – Dr. Carlton B. Goodlett Place, west side, from 333 feet to 353 feet south of McAllister Street and McAllister Street, south side, from 137 feet to 287 feet east of Van Ness Avenue.',
     'U. ESTABLISH – UNMETERED GENERAL PARKING, 1 HOUR TIME LIMIT, 7 AM TO 6 PM MONDAY THROUGH SATURDAY |  31st Avenue, east side, from 53 feet to 88 feet south of Taraval Street',
     'A. ESTABLISH – PERMIT PARKING, 6 AM TO 7 PM, MONDAY THROUGH FRIDAY – Grove Street, north side, between Van Ness Avenue and Polk Street; Grove Street, south side, from 266 feet to 358 feet east of Van Ness Avenue; Dr. Carlton B. Goodlett Place, east side, from 32 feet to 150 feet north of Grove Street',
     'B. ESTABLISH – PERMIT PARKING, AT ALL TIMES – Dr. Carlton B. Goodlett Place, west side, between McAllister Street and Grove Street; McAllister Street, south side, from 137 feet to 287 feet east of Van Ness Avenue',
     'C. ESTABLISH–TOWAWAY,NOPARKING,1:30PMTO10:30P.M.,MONDAYTO FRIDAY, EXCEPT SF PUBLIC WORKS VEHICLES – Ellis Street, south side, from 144 feet to 194 feet west of Taylor Street.',
     'U. ESTABLISH – UNMETERED GENERAL PARKING, 1 HOUR TIME LIMIT, 7 AM TO 6 PM MONDAY THROUGH SATURDAY |  32nd Avenue, east side, from 20 feet to 75 feet north of Taraval Street',
     'U. ESTABLISH – UNMETERED GENERAL PARKING, 1 HOUR TIME LIMIT, 7 AM TO 6 PM MONDAY THROUGH SATURDAY |  Taraval Street, south side, from 41st Avenue to 55 feet westerly',
     'U. ESTABLISH – UNMETERED GENERAL PARKING, 1 HOUR TIME LIMIT, 7 AM TO 6 PM MONDAY THROUGH SATURDAY |  Taraval Street, south side, from 29th Avenue to 30th Avenue',
     'U. ESTABLISH – UNMETERED GENERAL PARKING, 1 HOUR TIME LIMIT, 7 AM TO 6 PM MONDAY THROUGH SATURDAY |  33rd Avenue, east side, from 22 feet to 85 feet south of Taraval Street',
     'I. ESTABLISH – TOW AWAY, NO PARKING, 10:30 A.M. TO 7:30 P.M., MONDAY TO FRIDAY, EXCEPT SF PUBLIC WORKS VEHICLES – Valencia Street, west side, from 59 feet to 100 feet south of McCoppin Street.',
     'ESTABLISH - RESIDENTIAL PERMIT PARKING AREA D, 2-HOUR PARKING, 9 AM TO 5 PM, MONDAY THROUGH FRIDAY, EXCEPT VEHICLES WITH AREA D PERMITS Arbor Street, both sides, between Diamond Street and Conrad Street.',
     'U. ESTABLISH – UNMETERED GENERAL PARKING, 1 HOUR TIME LIMIT, 7 AM TO 6 PM MONDAY THROUGH SATURDAY |  40th Avenue, west side, from Taraval Street to 21 feet northerly',
     'A. ESTABLISH – TOW-AWAY, NO STOPPING ANYTIME − Mississippi Street, east side, from 17 feet to 45 feet north of 22nd Street.',
     'B. ESTABLISH – TOW AWAY NO STOPPING ANY TIME - Market Street, north side, from Octavia Boulevard to 111 feet westerly; Market Street, north side, from 191 feet west of Octavia Boulevard to Hermann Street; Market Street, north side, from Laguna Street to 94 feet westerly; Market Street, north side, from 174 feet west of Laguna Street to Duboce Street; Market Street, south side, from Guerrero Street to 85 feet easterly; Market Street, south side, from 165 feet east of Guerrero Street to Pearl Stre',
     'ESTABLISH - RESIDENTIAL PERMIT PARKING AREA Y, GENERAL METERED PARKING, NO TIME LIMIT, 9 AM TO 6 PM, MONDAY THROUGH SATURDAY, EXCEPT VEHICLES WITH AREA Y PERMITS, SIGNS ONLY - Colin P Kelly Jr Street, west side between Townsend Street and Brannan Street.',
     'ESTABLISH – 4-HOUR PARKING, 9 AM TO 6 PM, MONDAY THROUGH FRIDAY – Fairfax Avenue, both sides, from Phelps Street to 3rd Street\nESTABLISH – 4-HOUR PARKING, 9 AM TO 6 PM, MONDAY THROUGH FRIDAY – Fairfax Avenue, both sides, from Phelps Street to 3rd Street',
     'F. ESTABLISH – 4-HOUR PARKING, 7 AM TO 6 PM, MONDAY THROUGH SATURDAY - Division Street, north side, from 9th Street to Brannan Street; Brannan Street, both sides from Division Street to 9th Street; and 9th Street, west side, from Division Street to Brannan Street.',
     'C. ESTABLISH - TOW-AWAY NO PARKING, PERMITTED COMMUTER SHUTTLE ZONE ONLY, 6 AM TO 10 AM, MONDAY THROUGH FRIDAY - Bush Street, south side, from Larkin Street to 80 feet easterly',
     'K. ESTABLISH – NO PARKING ANYTIME − Mission Street, west side, from 222 feet to 280 feet north of 22nd Street.',
     'J. ESTABLISH – TOW AWAY, NO PARKING, 8:00 A.M. TO 6:00 P.M., MONDAY TO FRIDAY, EXCEPT VEHICLES DISPLAYING A VALID PERMIT ISSUED BY THE PORTUGUESE CONSULATE – Washington Street, north side, from 20 feet to 35 feet east of Presidio Avenue.',
     'U. ESTABLISH – UNMETERED GENERAL PARKING, 1 HOUR TIME LIMIT, 7 AM TO 6 PM MONDAY THROUGH SATURDAY |  Taraval Street, north side, from 41st Avenue to 20 feet westerly',
     'U. ESTABLISH – UNMETERED GENERAL PARKING, 1 HOUR TIME LIMIT, 7 AM TO 6 PM MONDAY THROUGH SATURDAY |  32nd Avenue, east side, from 25 feet to 70 feet feet south of Taraval Street',
     'E. ESTABLISH – TOW-AWAY, NO STOPPING ANY TIME − Potrero Avenue, east side, from 120 feet to 135 feet north of 16th Street.',
     'ESTABLISH – NO PARKING, ALL TIMES, EXCEPT CITY-OWNED SAN FRANCISCO POLICE DEPARTMENT VEHICLES DISPLAYING A PERMIT ISSUED BY THE SFMTA – 24th Avenue, east side, from 205 feet to 371 feet south of Santiago Street (166-foot zone)',
     'ESTABLISH – NO PARKING VEHICLES OVER 6 FEET HIGH − Naples Street, east side, from Geneva Avenue to 80 feet northerly.',
     'L. ESTABLISH – RESIDENTIAL PARKING PERMIT BUFFER AREA S AND I, 2-HOUR PARKING, 8 AM TO 9 PM, MONDAY THROUGH FRIDAY (SIGNS ONLY) – Guerrero Street, both sides, between Liberty Street and 20th Street (800 to 849 only).',
     'C. ESTABLISH – NO PARKING ANYTIME, EXCEPT CITY-OWNED VEHICLES MAINTAINED BY CENTRAL SHOPS – Selby Street, east side, from Hudson Avenue to Galvez Avenue; Toland Street, west side, from 100 feet to 350 feet north of Jerrold Avenue',
     'D. ESTABLISH – 1-HOUR PARKING, 9 AM TO 7 PM, MONDAY THROUGH FRIDAY, AND 9 AM TO 6 PM, SATURDAY − Lowell Street, south side, between Mission Street and Morse Street.',
     'J. ESTABLISH – GENERAL METERED PARKING, 4-HOUR TIME LIMIT, 9 AM TO 10PM, MONDAY THROUGH SATURDAY AND SPECIAL EVENT SUNDAYS − El Dorado Street, east side, between Channel Street and Long Bridge Street; El Dorado Street, west side, between Channel Street and Long Bridge Street.',
     'H. ESTABLISH – TOW AWAY NO STOPPING ANYTIME − Townsend Street, north side, from 6th Street to 83 feet westerly (removes one non-compliant blue zone and one Area Y RPP parking space)',
     'A. ESTABLISH - TOW-AWAY, NO PARKING ANYTIME – 17th Street, north side and south side, between Sanchez Street and Church Street',
     'B. ESTABLISH–TOWAWAY,NOPARKING,10A.M.TO7P.M.,MONDAYTO FRIDAY, EXCEPT SF PUBLIC WORKS VEHICLES – 16th Street, north side, from 95 feet to 117 feet west of Capp Street.',
     'SATURDAY − Division Street, north side, from 9th Street to Brannan Street; Brannan',
     'U. ESTABLISH – UNMETERED GENERAL PARKING, 1 HOUR TIME LIMIT, 7 AM TO 6 PM MONDAY THROUGH SATURDAY |  33rd Avenue, east side, from 23 feet to 72 feet north of Taraval Street',
     'F. ESTABLISH – TOW AWAY, NO PARKING, 12:30 P.M. TO 9:30 P.M., MONDAY TO FRIDAY, EXCEPT SF PUBLIC WORKS VEHICLES – Hyde Street, east side, from 44 feet to 72 feet north of Turk Street.',
     'E. ESTABLISH - GENERAL METERED PARKING, 4-HOUR TIME LIMIT, 9 AM TO 6 PM, MONDAY THROUGH SATURDAY – Laguna Street, west side, from 25 feet to 65 feet north of Hermann Street; Laguna Street, west side, from 27 feet to 93 feet south of Waller Street; Waller Street, south side, from 12 feet to 112 feet west of Octavia Street; Hermann Street, north side, from 15 feet to 95 feet west of Laguna Street; Hermann Street, south side, from 18 feet to 96 west of Laguna Street; Duboce Avenue, north side, from',
     'U. ESTABLISH – UNMETERED GENERAL PARKING, 1 HOUR TIME LIMIT, 7 AM TO 6 PM MONDAY THROUGH SATURDAY |  Taraval Street, north side, from 29th Avenue to 20 feet westerly\nU. ESTABLISH – UNMETERED GENERAL PARKING, 1 HOUR TIME LIMIT, 7 AM TO 6 PM MONDAY THROUGH SATURDAY |  Taraval Street, south side, from 29th Avenue to 30th Avenue\nU. ESTABLISH – UNMETERED GENERAL PARKING, 1 HOUR TIME LIMIT, 7 AM TO 6 PM MONDAY THROUGH SATURDAY |  Taraval Street, south side, from 29th Avenue to 30th Avenue',
     'ESTABLISH - RESIDENTIAL PERMIT PARKING AREA Y, GENERAL METERED PARKING, NO TIME LIMIT, 9 AM TO 6 PM, MONDAY THROUGH SATURDAY, EXCEPT VEHICLES WITH AREA Y PERMITS, SIGNS ONLY',
     'AA. ESTABLISH – PERMIT PARKING, 6 AM TO 7 PM, MONDAY THROUGH FRIDAY – Grove Street, north side, between Van Ness Avenue and Polk Street and Grove Street, south side, from 266 to 358 feet east of Van Ness Avenue.',
     'D. ESTABLISH – TOW AWAY, NO PARKING, 1:00 P.M. TO 10:00 P.M., MONDAY TO FRIDAY, EXCEPT SF PUBLIC WORKS VEHICLES – Golden Gate Avenue, south side, from 21 feet to 66 feet east of Jones Street.',
     'U. ESTABLISH – UNMETERED GENERAL PARKING, 1 HOUR TIME LIMIT, 7 AM TO 6 PM MONDAY THROUGH SATURDAY |  30th Avenue, west side, from Taraval Street to 23 feet southerly',
     'U. ESTABLISH – UNMETERED GENERAL PARKING, 1 HOUR TIME LIMIT, 7 AM TO 6 PM MONDAY THROUGH SATURDAY |  33rd Avenue, west side, from 35 feet to 70 feet south of Taraval Street',
     'E. ESTABLISH – RESIDENTIAL PERMIT PARKING AREA N, 2-HOUR PARKING, 9 AM TO 6 PM MONDAY THROUGH FRIDAY, EXCEPT VEHICLES WITH AREA N PERMITS − 9th Avenue, both sides, between Anza Street and Geary Boulevard',
     'F. ESTABLISH – TOW-AWAY, NO STOPPING ANYTIME − Jessie Street, south side, from 6th Street to western terminus',
     'D. ESTABLISH - TOW-AWAY NO PARKING, PERMITTED COMMUTER SHUTTLE ZONE ONLY, 4 PM TO 10 PM, MONDAY THROUGH FRIDAY Larkin Street, east side, from 9 to 92 feet north of Post Street and Pine Street, north side, from 42 to 141 feet east of Van Ness Avenue',
     'C. ESTABLISH - TOW AWAY NO STOPPING ANYTIME - Folsom Street, west side, from 13th Street to 135 feet northerly; and Folsom Street, south side, from 11th Street to 100 feet westerly',
     'F. ESTABLISH – 4-HOUR PARKING, 7 AM TO 6 PM, MONDAY THROUGH SATURDAY − Division Street, north side, from 9th Street to Brannan Street; Brannan Street, both sides, from Division Street to 9th Street; and 9th Street, west side, from Division Street to Brannan Street.',
     'D. ESTABLISH – TOW-AWAY NO STOPPING ANYTIME - Folsom Street, south side, from 10th Street to 160 Folsom Street, south side, from 103 feet to 122 feet east of 9th Street, Folsom Street, south side, from 203 feet to 236 feet east of 9th Street, Folsom Street, south side, from 184 feet to 241 feet west of 8th Street, Folsom Street, south side, from 8th Street to 5 feet easterly, Folsom Street, south side, from 67 feet to 77 feet east of 8th Street, Folsom Street, south side, from Rodgers Street to',
     'U. ESTABLISH – UNMETERED GENERAL PARKING, 1 HOUR TIME LIMIT, 7 AM TO 6 PM MONDAY THROUGH SATURDAY |  46th Avenue, west side, from Taraval Street to 100 feet northerly',
     'A. ESTABLISH – TOW AWAY, NO STOPPING ANYTIME - 7 th Street, east side, from King Street to 100 feet northerly; 7th Street, east side, from King Street to 365 feet southerly and 7th Street, east side, from 16th Street to 978 feet northerly;',
     'Street, both sides, from Division Street to 9th Street; and 9th Street, west side, from',
     'B. ESTABLISH – TOW-AWAY, NO STOPPING ANYTIME - 17th Street, south side, from 88 feet to 174 feet west of Valencia Street',
     'H. ESTABLISH – TOW-AWAY, NO STOPPING ANYTIME EXCEPT CITY-OWNED − MARKED SAN FRANCISCO POLICE DEPARTMENT VEHICLES; Eddy Street, south side, from Jones Street to 185 feet westerly; Eddy Street, north side, from 37 feet to 254 feet west of Jones Street; Eddy Street, north side, from 85 feet to 206 feet east of Jones Street; Jones Street, east side, from 31 feet to 115 feet north of Eddy Street; Jones Street, west side, from 5 feet to 84 feet north of Eddy Street; Jones Street, east side, from 21 fe',
     'ESTABLISH – 2-HOUR PARKING, MONDAY THROUGH FRIDAY, 8 AM TO 6 PM, EXCEPT VEHICLES WITH AREA Q PERMITS – Central Avenue, both sides, between Haight Street and Page Street',
     'ESTABLISH – 4-HOUR PARKING, 9 AM TO 6 PM, MONDAY THROUGH FRIDAY – Phelps Street, both sides, from Evans Street to Fairfax Avenue',
     'A. ESTABLISH – TOW-AWAY, NO PARKING ANYTIME − 14th Street, north side, from Trainor Street to 55 feet easterly.',
     'C. ESTABLISH – TRANSIT BOARDING ISLAND – TOW-AWAY NO STOPPING ANYTIME - Folsom Street, south side, from 5 feet to 48 feet east of 11th Street (11th/Folsom far side boarding island), Folsom Street, south side, from 5 feet to 57 feet east of 9th Street (9th/Folsom far side boarding island), Folsom Street, south side, from 5 feet to 67 feet east of 8th Street (8th/Folsom far side boarding island), Folsom Street, south side, from 5 feet to 70 feet east of 7th Street (7th/Folsom far side boarding isl',
     'ESTABLISH RESIDENTIAL PERMIT PARKING AREA Q, 2 HOUR PARKING, 8 AM TO 6PM Monday THROUGH FRIDAY, EXCEPT VEHICLES WITH AREA Q PERMIT']




```python
dictionary["SYM_RPP2"]
```




    ['leaf green, 2.5 pt, no dash | 2, M-F, 800-2100',
     'malachite green, 2.5 pt, no dash | 2, M-Su, 800-2100',
     'black, 2.5 pt, no dash | 2, M-F, 900-1700',
     'poinsettia red, 2.5 pt, no dash | 2, M-Sa, 800-1800',
     'black, 2.5 pt, no dash | 2, M-F, 800-1800',
     'seville orange, 2.5 pt, no dash | 2, M-F, 900-1600',
     'anemone violet, 2.5 pt, dash 3:1:1:1, interval 2 | 4, M-F, 800-1800',
     'lapis lazuli, 2.5 pt, dash 1:1, interval 2 | 1, M-F, 800-1800',
     'black, 2.5 pt, no dash | 2, M-Sa, 900-1800',
     'black, 2.5 pt, dash 1:1, interval 2 | 1, M-Sa, 800-2100',
     'poinsettia red, 2.5 pt, dash 1:1, interval 2 | 1, M-Sa, 900-2000',
     'lapis lazuli, 2.5 pt, dash 1:1, interval 2 | 1, M-Sa, 900-1800',
     'black, 2.5 pt, dash 1:1, interval 2 | 1, M-F, 800-1800',
     'black, 2.5 pt, dash 3:1, interval 2 | 3, M-F, 900-1800',
     'poinsettia red, 2.5 pt, no dash | 2, M-Sa, 900-2000',
     'SYM_RPP2\tblack, 2.0 pt, no dash | 2, M-F, 800-1800',
     'anemone violet, 2.5 pt, no dash | 2, M-F, 800-1600',
     'anemone violet, 2.0 pt, dash 3:1:1:1, interval 2 | 4, M-F, 800-1800',
     'black, 2.5 pt, no dash | 2, M-F, 800-1600',
     'seville orange, 2.5 pt, no dash | 2, M-F, 700-1800',
     'poinsettia red, 2.5 pt, no dash | 2, M-F, 800-2100',
     'poinsettia red, 2.5 pt, no dash | 2, M-Sa, 800-1600',
     'black, 2.5 pt, no dash | 2, M-F, 700-1800',
     'black, 2.5 pt, dash 3:1:1:1, interval 2 | 4, M-F, 800-1800',
     'lapis lazuli, 2.5 pt, no dash | 2, M-F, 800-1500',
     'anemone violet, 2.5 pt, no dash | 2, M-F, 800-1900',
     'poinsettia red, 2.5 pt, no dash | 2, M-Sa, 1800-2300',
     'leaf green, 2.5 pt, no dash | 2, M-Sa, 800-2300',
     'anemone violet, 2.0 pt, dash 3:1, interval 2 | 3, M-F, 800-1800',
     'lapis lazuli, 2.5 pt, no dash | 2, M-Su, 900-2200',
     'black, 2.0 pt, no dash | 2, M-F, 800-1800',
     'anemone violet, 2.5 pt, no dash | 2, M-Sa, 900-1800',
     'anemone violet, 2.5 pt, no dash | 2, M-Su, 700-2100',
     'leaf green, 2.5 pt, dash 1:1, interval 2 | 1, M-F, 900-1800',
     'poinsettia red, 2.5 pt, dash 3:1:1:1, interval 2 | 4, M-F, 800-1600',
     'lapis lazuli, 2.5 pt, dash 3:1, interval 2 | 3, M-F, 800-1800',
     'black, 2.5 pt, no dash | 2, M-F, 800-2100',
     'black, 2.5 pt, no dash | 2, M-Sa, 800-2100',
     'anemone violet, 2.5 pt, no dash | 2, M-F, 900-1800',
     'seville orange, 2.5 pt, no dash | 2, M-F, 800-2000',
     'leaf green, 2.5 pt, dash 1:1, interval 2 | 1, M-F, 700-2030',
     'lapis lazuli, 2.5 pt, no dash | 2, M-F, 900-1700',
     'poinsettia red, 2.5 pt, no dash | 2, M-Sa, 900-1600',
     'black, 2.5 pt, dash 1:1, interval 2 | 1, M-Su, 800-2200',
     'black, 2.0 pt, no dash | 2, M-F, 800-2100',
     'lapis lazuli, 2.5 pt, no dash | 2, M-F, 800-1800',
     'black, 2.5 pt, no dash | 2, M-F, 900-1800',
     'black, 2.5 pt, no dash | 2, M-Su, 800-2200',
     'anemone violet, 2.5 pt, no dash | 2, M-F, 900-2100',
     'poinsettia red, 2.5 pt, no dash | 2, M-F, 1600-2000',
     'balck, 2.5 pt, no dash  | 2, M0Su, 800-2200',
     'lapis lazuli, 2.5 pt, no dash | 2, M-F, 900-2000',
     'lapis lazuli, 2.5 pt, dash 3:1:1:1, interval 2 | 4, M-F, 900-2000',
     'black, 2.5 pt, no dash | 2, M-F, 800-1700',
     'anemone violet, 2.5 pt, dash 3:1:1:1, interval 2 | 4, M-F, 900-1800',
     'leaf green, 2.5 pt, no dash | 2, M-F, 700-1900',
     'c',
     'malachite green, 2.5 pt, dash 1:1, interval 2 | 1, M-Sa, 800-1800',
     'lapis lazuli, 2.5 pt, dash 3:1:1:1, interval 2 | 4, M-F, 800-1500',
     'lapis lazuli, 2.5 pt, dash 3:1:1:1, interval 2 | 4, M-F, 900-1700',
     'seville orange, 2.5 pt, no dash | 2, M-Sa, 800-2200',
     'leaf green, 2.0 pt, no dash | 2, M-F, 800-1700',
     'poinsettia red, 2.0 pt, no dash | 2, M-Sa, 800-2100',
     'black, 2.0 pt, dash 3:1:1:1, interval 2 | 4, M-F, 800-2100',
     'anemone violet, 2.5 pt, no dash | 2, M-F, 800-1800',
     'black, 2.5 pt, dash 3:1:1:1, interval 2 | 4, M-F, 900-1800',
     'poinsettia red, 2.5 pt, no dash | 2, M-Su, 900-1800',
     'seville orange, 2.5 pt, dash 3:1, interval 2 | 3, M-F, 900-1600',
     'lapis lazuli, 2.5 pt, no dash | 2, M-Sa, 900-1800',
     'seville orange, 2.0 pt, no dash | 2, M-F, 800-2000',
     'lapis lazuli, 2.5 pt, dash 3:1:1:1, interval 2 | 4, M-F, 800-1800',
     'black, 2.5 pt, dash 1:1, interval 2 | 1, M-F, 700-1800',
     'malachite green, 2.0 pt, no dash | 2, M-F, 900-2100']




```python
dictionary["EXCEPTIONS"]
```




    ['Yes. Portuguese Consulate vehicles are exempt.',
     'Yes. RPP holders are exempt from time limits.',
     'None. This regulation applies to all vehicles.',
     'Yes. RPP holders are exempt from meters.',
     'Only marked SFPD vehicles are able to park here.',
     'City-owned vehicles maintained by central shops.',
     'None. Regulation applies to all vehicles.',
     'Vehicles displaying a permit issued by the SFMTA.',
     'No',
     'Yes. SF Public Works vehicles are exempt.',
     'Yes. Typical passenger vehicles are exempt.',
     'SFPD vehicles with a permit from the SFMTA allowed']




```python
dictionary["FROM_TIME"]
```




    ['7am', '9am', '6pm', '12am', '0000', '2400', '10pm', '8am', '700', '4pm']




```python
dictionary["TO_TIME"]
```




    ['3pm',
     '830pm',
     '8pm',
     '12pm',
     '6pm',
     '11pm',
     '12am',
     '600',
     '1800',
     '9pm',
     '7pm',
     '10pm',
     '6am',
     '5pm',
     '2359',
     '2pm',
     '4pm']




```python
dictionary["shape"][:10]
```




    ['MULTILINESTRING ((-122.439735 37.77672, -122.43879 37.77684))',
     'MULTILINESTRING ((-122.43597 37.79149, -122.436104 37.792175))',
     'MULTILINESTRING ((-122.4647 37.74521, -122.46462 37.745224, -122.46453 37.74525, -122.46444 37.745293, -122.46431 37.74537, -122.46418 37.74547, -122.46405 37.74557, -122.4639 37.745693, -122.46378 37.74578, -122.463684 37.74586, -122.46367 37.745888))',
     'MULTILINESTRING ((-122.46083 37.76435, -122.45998 37.764397))',
     'MULTILINESTRING ((-122.47209 37.746826, -122.47205 37.74631, -122.47207 37.74595, -122.47209 37.745712, -122.47216 37.74537, -122.47218 37.745247, -122.4722 37.74518))',
     'MULTILINESTRING ((-122.44303 37.783787, -122.44288 37.783043))',
     'MULTILINESTRING ((-122.47285 37.78247, -122.47262 37.782482))',
     'MULTILINESTRING ((-122.40175 37.796566, -122.40175 37.79654, -122.40165 37.796036))',
     'MULTILINESTRING ((-122.45517 37.781246, -122.45496 37.78022))',
     'MULTILINESTRING ((-122.42484 37.778484, -122.42349 37.778656))']




```python
columns_with_missing_values = [col for col in data.columns if data[col].isnull().any()]
```


```python
for col in columns_with_missing_values:
    print(col)
```

    ID
    AGENCY
    REGULATION
    DAYS
    HOURS
    HRS_BEGIN
    HRS_END
    REGDETAILS
    MODIFIED
    EDITOR
    RPPAREA1
    RPPAREA2
    RPPAREA3
    FID_100
    LENGTH_FT
    CONFLICT
    ENACTED
    CREATED_US
    CREATED_DA
    LAST_EDITE
    LAST_EDI_1
    HRLIMIT
    CREATED_USER
    CREATED_DATE
    RPP_SYM
    MTAB_DATE
    MTAB_MOTION
    MTAB_RESO_TEXT
    SYM_RPP2
    GLOBALID
    EXCEPTIONS
    FROM_TIME
    TO_TIME
    shape
    


```python

```