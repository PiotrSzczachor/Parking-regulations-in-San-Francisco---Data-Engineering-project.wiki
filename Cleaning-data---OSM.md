```python
import pandas as pd
import numpy as np
```


```python
data = pd.read_csv("Parking_regulations__except_non-metered_color_curb_.csv")
```

# Chosing the most usefull columns - description
- ID column contains only nan and 0.0 values so we delete it
- HOURS contains the same information as HRS_BEGIN + HRS_END but in worse data format so we chose HRS_BEGIN & HOURS_END insted of HOURS
- Agency contains only 97 non-null values, which is only 1.2% of our data so we delete it
- HRS_BEGIN is the same as FROM_TIME but it has less null values and data format is better for us if we want to use this data set for some ML - example: 
    - 3am in FROM_TIME = 300 in HRS_BEGIN, 3pm in FROM_TIME = 1500 in HRS_BEGIN
- HRS_END is better than TIME_TO on the same basis as the above


```python
columns = ['REGULATION', 'DAYS', 'HRS_BEGIN', 'HRS_END', 'HRLIMIT', 'LAST_EDITED_USER', 'LAST_EDITED_DATE', 'EXCEPTIONS', 'shape']
```


```python
df = data[columns]
```


```python
df.head()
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
      <th>REGULATION</th>
      <th>DAYS</th>
      <th>HRS_BEGIN</th>
      <th>HRS_END</th>
      <th>HRLIMIT</th>
      <th>LAST_EDITED_USER</th>
      <th>LAST_EDITED_DATE</th>
      <th>EXCEPTIONS</th>
      <th>shape</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>Time limited</td>
      <td>M-Sa</td>
      <td>700.0</td>
      <td>1800.0</td>
      <td>1.0</td>
      <td>MTA</td>
      <td>20170513001346</td>
      <td>None. Regulation applies to all vehicles.</td>
      <td>MULTILINESTRING ((-122.49074 37.74207, -122.49...</td>
    </tr>
    <tr>
      <th>1</th>
      <td>Time limited</td>
      <td>M-F</td>
      <td>900.0</td>
      <td>1800.0</td>
      <td>4.0</td>
      <td>GCHAN</td>
      <td>20190820232238</td>
      <td>None. Regulation applies to all vehicles.</td>
      <td>MULTILINESTRING ((-122.38895 37.742348, -122.3...</td>
    </tr>
    <tr>
      <th>2</th>
      <td>Time limited</td>
      <td>M-F</td>
      <td>900.0</td>
      <td>1800.0</td>
      <td>4.0</td>
      <td>GCHAN</td>
      <td>20190820232234</td>
      <td>None. Regulation applies to all vehicles.</td>
      <td>MULTILINESTRING ((-122.38897 37.742317, -122.3...</td>
    </tr>
    <tr>
      <th>3</th>
      <td>Time limited</td>
      <td>M-F</td>
      <td>900.0</td>
      <td>1800.0</td>
      <td>4.0</td>
      <td>GCHAN</td>
      <td>20190820232309</td>
      <td>None. Regulation applies to all vehicles.</td>
      <td>MULTILINESTRING ((-122.388504 37.74297, -122.3...</td>
    </tr>
    <tr>
      <th>4</th>
      <td>No parking any time</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>RAYNELLCOOPER</td>
      <td>20191031234514</td>
      <td>None. Regulation applies to all vehicles.</td>
      <td>MULTILINESTRING ((-122.38898 37.764225, -122.3...</td>
    </tr>
  </tbody>
</table>
</div>




```python
print(df.REGULATION)
```

    0              Time limited
    1              Time limited
    2              Time limited
    3              Time limited
    4       No parking any time
                   ...         
    7742      Government permit
    7743      Government permit
    7744      Government permit
    7745      Government permit
    7746      Government permit
    Name: REGULATION, Length: 7747, dtype: object
    

# Remove the rows containing an empty value in REGULATION


```python
df.dropna(how = "any", subset = ["REGULATION"], inplace = True)
# rows_to_drop_indexes = []
# for index, row in df.iterrows():
#     if pd.isnull(row.REGULATION):
#         rows_to_drop_indexes.append(index)
# print(rows_to_drop_indexes)
```

    <ipython-input-145-85d1ac54c3c0>:1: SettingWithCopyWarning: 
    A value is trying to be set on a copy of a slice from a DataFrame
    
    See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
      df.dropna(how = "any", subset = ["REGULATION"], inplace = True)
    


```python
# df = df.drop(df.index[rows_to_drop_indexes])
```


```python
df.head()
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
      <th>REGULATION</th>
      <th>DAYS</th>
      <th>HRS_BEGIN</th>
      <th>HRS_END</th>
      <th>HRLIMIT</th>
      <th>LAST_EDITED_USER</th>
      <th>LAST_EDITED_DATE</th>
      <th>EXCEPTIONS</th>
      <th>shape</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>Time limited</td>
      <td>M-Sa</td>
      <td>700.0</td>
      <td>1800.0</td>
      <td>1.0</td>
      <td>MTA</td>
      <td>20170513001346</td>
      <td>None. Regulation applies to all vehicles.</td>
      <td>MULTILINESTRING ((-122.49074 37.74207, -122.49...</td>
    </tr>
    <tr>
      <th>1</th>
      <td>Time limited</td>
      <td>M-F</td>
      <td>900.0</td>
      <td>1800.0</td>
      <td>4.0</td>
      <td>GCHAN</td>
      <td>20190820232238</td>
      <td>None. Regulation applies to all vehicles.</td>
      <td>MULTILINESTRING ((-122.38895 37.742348, -122.3...</td>
    </tr>
    <tr>
      <th>2</th>
      <td>Time limited</td>
      <td>M-F</td>
      <td>900.0</td>
      <td>1800.0</td>
      <td>4.0</td>
      <td>GCHAN</td>
      <td>20190820232234</td>
      <td>None. Regulation applies to all vehicles.</td>
      <td>MULTILINESTRING ((-122.38897 37.742317, -122.3...</td>
    </tr>
    <tr>
      <th>3</th>
      <td>Time limited</td>
      <td>M-F</td>
      <td>900.0</td>
      <td>1800.0</td>
      <td>4.0</td>
      <td>GCHAN</td>
      <td>20190820232309</td>
      <td>None. Regulation applies to all vehicles.</td>
      <td>MULTILINESTRING ((-122.388504 37.74297, -122.3...</td>
    </tr>
    <tr>
      <th>4</th>
      <td>No parking any time</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>RAYNELLCOOPER</td>
      <td>20191031234514</td>
      <td>None. Regulation applies to all vehicles.</td>
      <td>MULTILINESTRING ((-122.38898 37.764225, -122.3...</td>
    </tr>
  </tbody>
</table>
</div>



# Lower case
As we can see below in not-number data we have duplicates like 'Time limited' and 'Time LImited' which are done by case sensitivity so we want to transform all strings into lower case


```python
regulations = np.unique([reg for reg in df.REGULATION if not pd.isnull(reg)])
for regulation in regulations:
    print(regulation)
```

    Government Permit
    Government permit
    Limited No Parking
    No Oversized Vehicles
    No Parking Anytime
    No Stopping
    No overnight parking
    No oversized vehicles
    No parking any time
    Paid + Permit
    Time LImited
    Time Limited
    Time limited
    


```python
string_cols = ['REGULATION', 'DAYS', 'LAST_EDITED_USER', 'EXCEPTIONS']
for column in string_cols:
    df[column] = df[column].str.lower()
# for col in string_cols:
#     for value in df[col]:
#         if isinstance(value, str):
#             df[col] = 
```

    <ipython-input-149-dbb70f597291>:3: SettingWithCopyWarning: 
    A value is trying to be set on a copy of a slice from a DataFrame.
    Try using .loc[row_indexer,col_indexer] = value instead
    
    See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
      df[column] = df[column].str.lower()
    


```python
df.head()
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
      <th>REGULATION</th>
      <th>DAYS</th>
      <th>HRS_BEGIN</th>
      <th>HRS_END</th>
      <th>HRLIMIT</th>
      <th>LAST_EDITED_USER</th>
      <th>LAST_EDITED_DATE</th>
      <th>EXCEPTIONS</th>
      <th>shape</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>time limited</td>
      <td>m-sa</td>
      <td>700.0</td>
      <td>1800.0</td>
      <td>1.0</td>
      <td>mta</td>
      <td>20170513001346</td>
      <td>none. regulation applies to all vehicles.</td>
      <td>MULTILINESTRING ((-122.49074 37.74207, -122.49...</td>
    </tr>
    <tr>
      <th>1</th>
      <td>time limited</td>
      <td>m-f</td>
      <td>900.0</td>
      <td>1800.0</td>
      <td>4.0</td>
      <td>gchan</td>
      <td>20190820232238</td>
      <td>none. regulation applies to all vehicles.</td>
      <td>MULTILINESTRING ((-122.38895 37.742348, -122.3...</td>
    </tr>
    <tr>
      <th>2</th>
      <td>time limited</td>
      <td>m-f</td>
      <td>900.0</td>
      <td>1800.0</td>
      <td>4.0</td>
      <td>gchan</td>
      <td>20190820232234</td>
      <td>none. regulation applies to all vehicles.</td>
      <td>MULTILINESTRING ((-122.38897 37.742317, -122.3...</td>
    </tr>
    <tr>
      <th>3</th>
      <td>time limited</td>
      <td>m-f</td>
      <td>900.0</td>
      <td>1800.0</td>
      <td>4.0</td>
      <td>gchan</td>
      <td>20190820232309</td>
      <td>none. regulation applies to all vehicles.</td>
      <td>MULTILINESTRING ((-122.388504 37.74297, -122.3...</td>
    </tr>
    <tr>
      <th>4</th>
      <td>no parking any time</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>raynellcooper</td>
      <td>20191031234514</td>
      <td>none. regulation applies to all vehicles.</td>
      <td>MULTILINESTRING ((-122.38898 37.764225, -122.3...</td>
    </tr>
  </tbody>
</table>
</div>



# Remove the rows containing an empty value in shape


```python
df.dropna(how = "any", subset = ["shape"], inplace = True)
# rows_to_drop_indexes = []
# for index, row in df.iterrows():
#     if pd.isnull(row['shape']):
#         rows_to_drop_indexes.append(index)
# print(rows_to_drop_indexes)
```

    <ipython-input-151-5eb027e99191>:1: SettingWithCopyWarning: 
    A value is trying to be set on a copy of a slice from a DataFrame
    
    See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
      df.dropna(how = "any", subset = ["shape"], inplace = True)
    


```python
# df = df.drop(df.index[rows_to_drop_indexes])
```


```python
df.info()
```

    <class 'pandas.core.frame.DataFrame'>
    Int64Index: 7723 entries, 0 to 7746
    Data columns (total 9 columns):
     #   Column            Non-Null Count  Dtype  
    ---  ------            --------------  -----  
     0   REGULATION        7723 non-null   object 
     1   DAYS              7455 non-null   object 
     2   HRS_BEGIN         7635 non-null   float64
     3   HRS_END           7635 non-null   float64
     4   HRLIMIT           7472 non-null   float64
     5   LAST_EDITED_USER  7723 non-null   object 
     6   LAST_EDITED_DATE  7723 non-null   int64  
     7   EXCEPTIONS        7617 non-null   object 
     8   shape             7723 non-null   object 
    dtypes: float64(3), int64(1), object(5)
    memory usage: 603.4+ KB
    

# Get regulations names


```python
regulations = np.unique([reg for reg in df.REGULATION if not pd.isnull(reg)])
print(regulations)
```

    ['government permit' 'limited no parking' 'no overnight parking'
     'no oversized vehicles' 'no parking any time' 'no parking anytime'
     'no stopping' 'paid + permit' 'time limited']
    


```python
shapes = [[row['shape'] for _, row in df.iterrows() if row.REGULATION == reg] for reg in regulations]

```

# Create dictionary regulation_name: shape


```python
shapes_dict = {reg: shape for reg, shape in zip(regulations, shapes)}

```

# Open Street Map


```python
import geopandas as gpd
from shapely.geometry import multilinestring
from shapely import wkt
```


```python
df['shape'] = df['shape'].apply(wkt.loads)
```

    <ipython-input-158-59dc1a808019>:1: SettingWithCopyWarning: 
    A value is trying to be set on a copy of a slice from a DataFrame.
    Try using .loc[row_indexer,col_indexer] = value instead
    
    See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
      df['shape'] = df['shape'].apply(wkt.loads)
    


```python
geo_df = gpd.GeoDataFrame(df, geometry=df['shape'])
```


```python
geo_df
```

    D:\Anaconda\lib\site-packages\pandas\core\dtypes\inference.py:383: ShapelyDeprecationWarning: Iteration over multi-part geometries is deprecated and will be removed in Shapely 2.0. Use the `geoms` property to access the constituent parts of a multi-part geometry.
      iter(obj)  # Can iterate over it.
    D:\Anaconda\lib\site-packages\pandas\core\dtypes\inference.py:384: ShapelyDeprecationWarning: __len__ for multi-part geometries is deprecated and will be removed in Shapely 2.0. Check the length of the `geoms` property instead to get the  number of parts of a multi-part geometry.
      len(obj)  # Has a length associated with it.
    D:\Anaconda\lib\site-packages\pandas\io\formats\printing.py:117: ShapelyDeprecationWarning: Iteration over multi-part geometries is deprecated and will be removed in Shapely 2.0. Use the `geoms` property to access the constituent parts of a multi-part geometry.
      s = iter(seq)
    D:\Anaconda\lib\site-packages\pandas\io\formats\printing.py:121: ShapelyDeprecationWarning: __len__ for multi-part geometries is deprecated and will be removed in Shapely 2.0. Check the length of the `geoms` property instead to get the  number of parts of a multi-part geometry.
      for i in range(min(nitems, len(seq)))
    D:\Anaconda\lib\site-packages\pandas\io\formats\printing.py:125: ShapelyDeprecationWarning: __len__ for multi-part geometries is deprecated and will be removed in Shapely 2.0. Check the length of the `geoms` property instead to get the  number of parts of a multi-part geometry.
      if nitems < len(seq):
    D:\Anaconda\lib\site-packages\pandas\core\dtypes\inference.py:383: ShapelyDeprecationWarning: Iteration over multi-part geometries is deprecated and will be removed in Shapely 2.0. Use the `geoms` property to access the constituent parts of a multi-part geometry.
      iter(obj)  # Can iterate over it.
    D:\Anaconda\lib\site-packages\pandas\core\dtypes\inference.py:384: ShapelyDeprecationWarning: __len__ for multi-part geometries is deprecated and will be removed in Shapely 2.0. Check the length of the `geoms` property instead to get the  number of parts of a multi-part geometry.
      len(obj)  # Has a length associated with it.
    D:\Anaconda\lib\site-packages\pandas\io\formats\printing.py:117: ShapelyDeprecationWarning: Iteration over multi-part geometries is deprecated and will be removed in Shapely 2.0. Use the `geoms` property to access the constituent parts of a multi-part geometry.
      s = iter(seq)
    D:\Anaconda\lib\site-packages\pandas\io\formats\printing.py:121: ShapelyDeprecationWarning: __len__ for multi-part geometries is deprecated and will be removed in Shapely 2.0. Check the length of the `geoms` property instead to get the  number of parts of a multi-part geometry.
      for i in range(min(nitems, len(seq)))
    D:\Anaconda\lib\site-packages\pandas\io\formats\printing.py:125: ShapelyDeprecationWarning: __len__ for multi-part geometries is deprecated and will be removed in Shapely 2.0. Check the length of the `geoms` property instead to get the  number of parts of a multi-part geometry.
      if nitems < len(seq):
    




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
      <th>REGULATION</th>
      <th>DAYS</th>
      <th>HRS_BEGIN</th>
      <th>HRS_END</th>
      <th>HRLIMIT</th>
      <th>LAST_EDITED_USER</th>
      <th>LAST_EDITED_DATE</th>
      <th>EXCEPTIONS</th>
      <th>shape</th>
      <th>geometry</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>time limited</td>
      <td>m-sa</td>
      <td>700.0</td>
      <td>1800.0</td>
      <td>1.0</td>
      <td>mta</td>
      <td>20170513001346</td>
      <td>none. regulation applies to all vehicles.</td>
      <td>(LINESTRING (-122.49074 37.74207, -122.490746 ...</td>
      <td>MULTILINESTRING ((-122.49074 37.74207, -122.49...</td>
    </tr>
    <tr>
      <th>1</th>
      <td>time limited</td>
      <td>m-f</td>
      <td>900.0</td>
      <td>1800.0</td>
      <td>4.0</td>
      <td>gchan</td>
      <td>20190820232238</td>
      <td>none. regulation applies to all vehicles.</td>
      <td>(LINESTRING (-122.38895 37.742348, -122.38822 ...</td>
      <td>MULTILINESTRING ((-122.38895 37.74235, -122.38...</td>
    </tr>
    <tr>
      <th>2</th>
      <td>time limited</td>
      <td>m-f</td>
      <td>900.0</td>
      <td>1800.0</td>
      <td>4.0</td>
      <td>gchan</td>
      <td>20190820232234</td>
      <td>none. regulation applies to all vehicles.</td>
      <td>(LINESTRING (-122.38897 37.742317, -122.38824 ...</td>
      <td>MULTILINESTRING ((-122.38897 37.74232, -122.38...</td>
    </tr>
    <tr>
      <th>3</th>
      <td>time limited</td>
      <td>m-f</td>
      <td>900.0</td>
      <td>1800.0</td>
      <td>4.0</td>
      <td>gchan</td>
      <td>20190820232309</td>
      <td>none. regulation applies to all vehicles.</td>
      <td>(LINESTRING (-122.388504 37.74297, -122.38902 ...</td>
      <td>MULTILINESTRING ((-122.38850 37.74297, -122.38...</td>
    </tr>
    <tr>
      <th>4</th>
      <td>no parking any time</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>raynellcooper</td>
      <td>20191031234514</td>
      <td>none. regulation applies to all vehicles.</td>
      <td>(LINESTRING (-122.38898 37.764225, -122.38886 ...</td>
      <td>MULTILINESTRING ((-122.38898 37.76423, -122.38...</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>7742</th>
      <td>government permit</td>
      <td>NaN</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>NaN</td>
      <td>joelmandella</td>
      <td>20180221010035</td>
      <td>sfpd vehicles with a permit from the sfmta all...</td>
      <td>(LINESTRING (-122.431915 37.78001, -122.43196 ...</td>
      <td>MULTILINESTRING ((-122.43192 37.78001, -122.43...</td>
    </tr>
    <tr>
      <th>7743</th>
      <td>government permit</td>
      <td>NaN</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>mta</td>
      <td>20160909230726</td>
      <td>NaN</td>
      <td>(LINESTRING (-122.40362 37.77529, -122.403206 ...</td>
      <td>MULTILINESTRING ((-122.40362 37.77529, -122.40...</td>
    </tr>
    <tr>
      <th>7744</th>
      <td>government permit</td>
      <td>NaN</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>mta</td>
      <td>20160909230528</td>
      <td>NaN</td>
      <td>(LINESTRING (-122.40477 37.774487, -122.40455 ...</td>
      <td>MULTILINESTRING ((-122.40477 37.77449, -122.40...</td>
    </tr>
    <tr>
      <th>7745</th>
      <td>government permit</td>
      <td>NaN</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>NaN</td>
      <td>joelmandella</td>
      <td>20180103003553</td>
      <td>NaN</td>
      <td>(LINESTRING (-122.412445 37.783684, -122.41247...</td>
      <td>MULTILINESTRING ((-122.41245 37.78368, -122.41...</td>
    </tr>
    <tr>
      <th>7746</th>
      <td>government permit</td>
      <td>NaN</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>mta</td>
      <td>20160909230456</td>
      <td>NaN</td>
      <td>(LINESTRING (-122.40556 37.77506, -122.4052 37...</td>
      <td>MULTILINESTRING ((-122.40556 37.77506, -122.40...</td>
    </tr>
  </tbody>
</table>
<p>7723 rows × 10 columns</p>
</div>




```python
from pyrosm import get_data
from pyrosm import OSM
```


```python
sf = get_data("San Francisco")
```


```python
print(sf)
```

    C:\Users\Piotr\AppData\Local\Temp\pyrosm\SanFrancisco.osm.pbf
    


```python
osm = OSM(sf)
roads = osm.get_network()
roads.plot()
```




    <AxesSubplot:>




    
![output_32_1](uploads/0ee1c908197aaae117266b0acfa867bb/output_32_1.png)
    



```python
roads.head()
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
      <th>access</th>
      <th>area</th>
      <th>bicycle</th>
      <th>bridge</th>
      <th>busway</th>
      <th>cycleway</th>
      <th>est_width</th>
      <th>foot</th>
      <th>footway</th>
      <th>highway</th>
      <th>...</th>
      <th>tunnel</th>
      <th>turn</th>
      <th>width</th>
      <th>id</th>
      <th>timestamp</th>
      <th>version</th>
      <th>tags</th>
      <th>osm_type</th>
      <th>geometry</th>
      <th>length</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>residential</td>
      <td>...</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>5004035</td>
      <td>0</td>
      <td>-1</td>
      <td>None</td>
      <td>way</td>
      <td>MULTILINESTRING ((-122.41648 37.79905, -122.41...</td>
      <td>75.0</td>
    </tr>
    <tr>
      <th>1</th>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>residential</td>
      <td>...</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>7373728</td>
      <td>0</td>
      <td>-1</td>
      <td>None</td>
      <td>way</td>
      <td>MULTILINESTRING ((-122.40013 37.77428, -122.40...</td>
      <td>98.0</td>
    </tr>
    <tr>
      <th>2</th>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>residential</td>
      <td>...</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>7373736</td>
      <td>0</td>
      <td>-1</td>
      <td>{"name:etymology:wikidata":"Q107178240"}</td>
      <td>way</td>
      <td>MULTILINESTRING ((-122.40013 37.77428, -122.39...</td>
      <td>534.0</td>
    </tr>
    <tr>
      <th>3</th>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>residential</td>
      <td>...</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>7448875</td>
      <td>0</td>
      <td>-1</td>
      <td>{"name:etymology:wikidata":"Q16105754"}</td>
      <td>way</td>
      <td>MULTILINESTRING ((-122.39110 37.76967, -122.39...</td>
      <td>147.0</td>
    </tr>
    <tr>
      <th>4</th>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>track</td>
      <td>...</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>7715657</td>
      <td>0</td>
      <td>-1</td>
      <td>{"created_by":"JOSM","motorcycle":"no"}</td>
      <td>way</td>
      <td>MULTILINESTRING ((-122.32459 37.88995, -122.32...</td>
      <td>274.0</td>
    </tr>
  </tbody>
</table>
<p>5 rows × 38 columns</p>
</div>




```python
buildings = osm.get_buildings()
buildings.plot()
```




    <AxesSubplot:>




    
![output_34_1](uploads/cdb02f017ad24978f98f626a5d55681a/output_34_1.png)
    



```python
buildings.head()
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
      <th>addr:city</th>
      <th>addr:country</th>
      <th>addr:full</th>
      <th>addr:housenumber</th>
      <th>addr:housename</th>
      <th>addr:postcode</th>
      <th>addr:street</th>
      <th>email</th>
      <th>name</th>
      <th>opening_hours</th>
      <th>...</th>
      <th>start_date</th>
      <th>wikipedia</th>
      <th>id</th>
      <th>timestamp</th>
      <th>version</th>
      <th>geometry</th>
      <th>tags</th>
      <th>osm_type</th>
      <th>addr:place</th>
      <th>changeset</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>...</td>
      <td>None</td>
      <td>None</td>
      <td>8915166</td>
      <td>0</td>
      <td>-1</td>
      <td>POLYGON ((-122.43349 37.79001, -122.43345 37.7...</td>
      <td>None</td>
      <td>way</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>1</th>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>...</td>
      <td>None</td>
      <td>None</td>
      <td>23652511</td>
      <td>0</td>
      <td>-1</td>
      <td>POLYGON ((-122.34144 37.59000, -122.34103 37.5...</td>
      <td>None</td>
      <td>way</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>2</th>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>...</td>
      <td>None</td>
      <td>None</td>
      <td>23652518</td>
      <td>0</td>
      <td>-1</td>
      <td>POLYGON ((-122.34916 37.59104, -122.34940 37.5...</td>
      <td>None</td>
      <td>way</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>3</th>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>...</td>
      <td>None</td>
      <td>None</td>
      <td>23652522</td>
      <td>0</td>
      <td>-1</td>
      <td>POLYGON ((-122.35737 37.59113, -122.35655 37.5...</td>
      <td>{"area":"yes"}</td>
      <td>way</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
    <tr>
      <th>4</th>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>None</td>
      <td>...</td>
      <td>None</td>
      <td>None</td>
      <td>23652526</td>
      <td>0</td>
      <td>-1</td>
      <td>POLYGON ((-122.33958 37.58877, -122.33953 37.5...</td>
      <td>None</td>
      <td>way</td>
      <td>NaN</td>
      <td>NaN</td>
    </tr>
  </tbody>
</table>
<p>5 rows × 40 columns</p>
</div>




```python
roads.columns
```




    Index(['access', 'area', 'bicycle', 'bridge', 'busway', 'cycleway',
           'est_width', 'foot', 'footway', 'highway', 'junction', 'lanes', 'lit',
           'maxspeed', 'motorcar', 'motor_vehicle', 'name', 'oneway', 'overtaking',
           'path', 'psv', 'ref', 'service', 'segregated', 'sidewalk', 'smoothness',
           'surface', 'tracktype', 'tunnel', 'turn', 'width', 'id', 'timestamp',
           'version', 'tags', 'osm_type', 'geometry', 'length'],
          dtype='object')




```python
buildings.columns
```




    Index(['addr:city', 'addr:country', 'addr:full', 'addr:housenumber',
           'addr:housename', 'addr:postcode', 'addr:street', 'email', 'name',
           'opening_hours', 'operator', 'phone', 'ref', 'url', 'website',
           'building', 'amenity', 'building:flats', 'building:levels',
           'building:material', 'building:min_level', 'building:use', 'craft',
           'height', 'internet_access', 'landuse', 'levels', 'office', 'shop',
           'source', 'start_date', 'wikipedia', 'id', 'timestamp', 'version',
           'geometry', 'tags', 'osm_type', 'addr:place', 'changeset'],
          dtype='object')




```python
roads_usefull_cols = ['access', 'highway', 'name', 'geometry']
cleaned_roads = roads[roads_usefull_cols]
```


```python
cleaned_roads.head()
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
      <th>access</th>
      <th>highway</th>
      <th>name</th>
      <th>geometry</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>None</td>
      <td>residential</td>
      <td>Macondray Lane</td>
      <td>MULTILINESTRING ((-122.41648 37.79905, -122.41...</td>
    </tr>
    <tr>
      <th>1</th>
      <td>None</td>
      <td>residential</td>
      <td>6th Street</td>
      <td>MULTILINESTRING ((-122.40013 37.77428, -122.40...</td>
    </tr>
    <tr>
      <th>2</th>
      <td>None</td>
      <td>residential</td>
      <td>Bluxome Street</td>
      <td>MULTILINESTRING ((-122.40013 37.77428, -122.39...</td>
    </tr>
    <tr>
      <th>3</th>
      <td>None</td>
      <td>residential</td>
      <td>Nelson Rising Lane</td>
      <td>MULTILINESTRING ((-122.39110 37.76967, -122.39...</td>
    </tr>
    <tr>
      <th>4</th>
      <td>None</td>
      <td>track</td>
      <td>None</td>
      <td>MULTILINESTRING ((-122.32459 37.88995, -122.32...</td>
    </tr>
  </tbody>
</table>
</div>




```python
combined_df = gpd.sjoin_nearest(geo_df, cleaned_roads, max_distance=5)
```

    <ipython-input-180-9ef765586c41>:1: UserWarning: CRS mismatch between the CRS of left geometries and the CRS of right geometries.
    Use `to_crs()` to reproject one of the input geometries to match the CRS of the other.
    
    Left CRS: None
    Right CRS: EPSG:4326
    
      combined_df = gpd.sjoin_nearest(geo_df, cleaned_roads, max_distance=5)
    D:\Anaconda\lib\site-packages\geopandas\array.py:341: UserWarning: Geometry is in a geographic CRS. Results from 'sjoin_nearest' are likely incorrect. Use 'GeoSeries.to_crs()' to re-project geometries to a projected CRS before this operation.
    
      warnings.warn(
    


```python
combined_df
```

    D:\Anaconda\lib\site-packages\pandas\core\dtypes\inference.py:383: ShapelyDeprecationWarning: Iteration over multi-part geometries is deprecated and will be removed in Shapely 2.0. Use the `geoms` property to access the constituent parts of a multi-part geometry.
      iter(obj)  # Can iterate over it.
    D:\Anaconda\lib\site-packages\pandas\core\dtypes\inference.py:384: ShapelyDeprecationWarning: __len__ for multi-part geometries is deprecated and will be removed in Shapely 2.0. Check the length of the `geoms` property instead to get the  number of parts of a multi-part geometry.
      len(obj)  # Has a length associated with it.
    D:\Anaconda\lib\site-packages\pandas\io\formats\printing.py:117: ShapelyDeprecationWarning: Iteration over multi-part geometries is deprecated and will be removed in Shapely 2.0. Use the `geoms` property to access the constituent parts of a multi-part geometry.
      s = iter(seq)
    D:\Anaconda\lib\site-packages\pandas\io\formats\printing.py:121: ShapelyDeprecationWarning: __len__ for multi-part geometries is deprecated and will be removed in Shapely 2.0. Check the length of the `geoms` property instead to get the  number of parts of a multi-part geometry.
      for i in range(min(nitems, len(seq)))
    D:\Anaconda\lib\site-packages\pandas\io\formats\printing.py:125: ShapelyDeprecationWarning: __len__ for multi-part geometries is deprecated and will be removed in Shapely 2.0. Check the length of the `geoms` property instead to get the  number of parts of a multi-part geometry.
      if nitems < len(seq):
    D:\Anaconda\lib\site-packages\pandas\core\dtypes\inference.py:383: ShapelyDeprecationWarning: Iteration over multi-part geometries is deprecated and will be removed in Shapely 2.0. Use the `geoms` property to access the constituent parts of a multi-part geometry.
      iter(obj)  # Can iterate over it.
    D:\Anaconda\lib\site-packages\pandas\core\dtypes\inference.py:384: ShapelyDeprecationWarning: __len__ for multi-part geometries is deprecated and will be removed in Shapely 2.0. Check the length of the `geoms` property instead to get the  number of parts of a multi-part geometry.
      len(obj)  # Has a length associated with it.
    D:\Anaconda\lib\site-packages\pandas\io\formats\printing.py:117: ShapelyDeprecationWarning: Iteration over multi-part geometries is deprecated and will be removed in Shapely 2.0. Use the `geoms` property to access the constituent parts of a multi-part geometry.
      s = iter(seq)
    D:\Anaconda\lib\site-packages\pandas\io\formats\printing.py:121: ShapelyDeprecationWarning: __len__ for multi-part geometries is deprecated and will be removed in Shapely 2.0. Check the length of the `geoms` property instead to get the  number of parts of a multi-part geometry.
      for i in range(min(nitems, len(seq)))
    D:\Anaconda\lib\site-packages\pandas\io\formats\printing.py:125: ShapelyDeprecationWarning: __len__ for multi-part geometries is deprecated and will be removed in Shapely 2.0. Check the length of the `geoms` property instead to get the  number of parts of a multi-part geometry.
      if nitems < len(seq):
    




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
      <th>REGULATION</th>
      <th>DAYS</th>
      <th>HRS_BEGIN</th>
      <th>HRS_END</th>
      <th>HRLIMIT</th>
      <th>LAST_EDITED_USER</th>
      <th>LAST_EDITED_DATE</th>
      <th>EXCEPTIONS</th>
      <th>shape</th>
      <th>geometry</th>
      <th>index_right</th>
      <th>access</th>
      <th>highway</th>
      <th>name</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>time limited</td>
      <td>m-sa</td>
      <td>700.0</td>
      <td>1800.0</td>
      <td>1.0</td>
      <td>mta</td>
      <td>20170513001346</td>
      <td>none. regulation applies to all vehicles.</td>
      <td>(LINESTRING (-122.49074 37.74207, -122.490746 ...</td>
      <td>MULTILINESTRING ((-122.49074 37.74207, -122.49...</td>
      <td>27106</td>
      <td>None</td>
      <td>residential</td>
      <td>33rd Avenue</td>
    </tr>
    <tr>
      <th>1</th>
      <td>time limited</td>
      <td>m-f</td>
      <td>900.0</td>
      <td>1800.0</td>
      <td>4.0</td>
      <td>gchan</td>
      <td>20190820232238</td>
      <td>none. regulation applies to all vehicles.</td>
      <td>(LINESTRING (-122.38895 37.742348, -122.38822 ...</td>
      <td>MULTILINESTRING ((-122.38895 37.74235, -122.38...</td>
      <td>46820</td>
      <td>None</td>
      <td>footway</td>
      <td>None</td>
    </tr>
    <tr>
      <th>2</th>
      <td>time limited</td>
      <td>m-f</td>
      <td>900.0</td>
      <td>1800.0</td>
      <td>4.0</td>
      <td>gchan</td>
      <td>20190820232234</td>
      <td>none. regulation applies to all vehicles.</td>
      <td>(LINESTRING (-122.38897 37.742317, -122.38824 ...</td>
      <td>MULTILINESTRING ((-122.38897 37.74232, -122.38...</td>
      <td>46820</td>
      <td>None</td>
      <td>footway</td>
      <td>None</td>
    </tr>
    <tr>
      <th>1</th>
      <td>time limited</td>
      <td>m-f</td>
      <td>900.0</td>
      <td>1800.0</td>
      <td>4.0</td>
      <td>gchan</td>
      <td>20190820232238</td>
      <td>none. regulation applies to all vehicles.</td>
      <td>(LINESTRING (-122.38895 37.742348, -122.38822 ...</td>
      <td>MULTILINESTRING ((-122.38895 37.74235, -122.38...</td>
      <td>739</td>
      <td>None</td>
      <td>primary</td>
      <td>3rd Street</td>
    </tr>
    <tr>
      <th>2</th>
      <td>time limited</td>
      <td>m-f</td>
      <td>900.0</td>
      <td>1800.0</td>
      <td>4.0</td>
      <td>gchan</td>
      <td>20190820232234</td>
      <td>none. regulation applies to all vehicles.</td>
      <td>(LINESTRING (-122.38897 37.742317, -122.38824 ...</td>
      <td>MULTILINESTRING ((-122.38897 37.74232, -122.38...</td>
      <td>27143</td>
      <td>None</td>
      <td>primary</td>
      <td>3rd Street</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>7741</th>
      <td>government permit</td>
      <td>NaN</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>mta</td>
      <td>20160909230609</td>
      <td>NaN</td>
      <td>(LINESTRING (-122.40382 37.776268, -122.4034 3...</td>
      <td>MULTILINESTRING ((-122.40382 37.77627, -122.40...</td>
      <td>2408</td>
      <td>None</td>
      <td>residential</td>
      <td>Harriet Street</td>
    </tr>
    <tr>
      <th>7743</th>
      <td>government permit</td>
      <td>NaN</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>mta</td>
      <td>20160909230726</td>
      <td>NaN</td>
      <td>(LINESTRING (-122.40362 37.77529, -122.403206 ...</td>
      <td>MULTILINESTRING ((-122.40362 37.77529, -122.40...</td>
      <td>2408</td>
      <td>None</td>
      <td>residential</td>
      <td>Harriet Street</td>
    </tr>
    <tr>
      <th>7742</th>
      <td>government permit</td>
      <td>NaN</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>NaN</td>
      <td>joelmandella</td>
      <td>20180221010035</td>
      <td>sfpd vehicles with a permit from the sfmta all...</td>
      <td>(LINESTRING (-122.431915 37.78001, -122.43196 ...</td>
      <td>MULTILINESTRING ((-122.43192 37.78001, -122.43...</td>
      <td>38398</td>
      <td>None</td>
      <td>service</td>
      <td>None</td>
    </tr>
    <tr>
      <th>7744</th>
      <td>government permit</td>
      <td>NaN</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>mta</td>
      <td>20160909230528</td>
      <td>NaN</td>
      <td>(LINESTRING (-122.40477 37.774487, -122.40455 ...</td>
      <td>MULTILINESTRING ((-122.40477 37.77449, -122.40...</td>
      <td>55010</td>
      <td>None</td>
      <td>secondary</td>
      <td>Bryant Street</td>
    </tr>
    <tr>
      <th>7746</th>
      <td>government permit</td>
      <td>NaN</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>mta</td>
      <td>20160909230456</td>
      <td>NaN</td>
      <td>(LINESTRING (-122.40556 37.77506, -122.4052 37...</td>
      <td>MULTILINESTRING ((-122.40556 37.77506, -122.40...</td>
      <td>39181</td>
      <td>None</td>
      <td>service</td>
      <td>None</td>
    </tr>
  </tbody>
</table>
<p>8575 rows × 14 columns</p>
</div>




```python
combined_df.plot()
```




    <AxesSubplot:>




    
![output_42_1](uploads/7b8256af1e0a5d715c825909a2a54de9/output_42_1.png)
    


# Regulation area plots


```python
for reg in regulations:
    print(reg)
    tmp_df = combined_df[combined_df['REGULATION'] == reg]
    plot = tmp_df.plot()
```

    government permit
    limited no parking
    no overnight parking
    no oversized vehicles
    no parking any time
    no parking anytime
    no stopping
    paid + permit
    time limited
    


    
![output_44_1](uploads/ddbbc2270ce18d688b2a80624fa3c37b/output_44_1.png)

![output_44_2](uploads/279eb19730170873617ea092ebaac18d/output_44_2.png)

![output_44_3](uploads/acf207db7aff4283d98c1714769de65f/output_44_3.png)

![output_44_4](uploads/b2d904b2e2f3159f3ba0d44f14c27488/output_44_4.png)

![output_44_5](uploads/b4a1fa475f5aed5963265a46828c68c9/output_44_5.png)

![output_44_6](uploads/08eb51a7d583af43741ad2f788d5bdea/output_44_6.png)

![output_44_7](uploads/468785d2478272ecff921a698903b98c/output_44_7.png)

![output_44_8](uploads/f733b2a39b012340770572af3eeaa49a/output_44_8.png)

![output_44_9](uploads/bef3cf9cd67b4c96c9943da4ffde9628/output_44_9.png)
    



```python

```








