## _26_ _April_ _2022_ [Dataset analysis](https://gitlab.kis.agh.edu.pl/data-engineering-2022/i12-parking-regulations-in-san-francisco/-/wikis/Dataset-analysis)
DONE: 

data analysis which included:
- describing the semantics of attributes
- verifying data completeness 
- defining attributes types 
<a/>
TO DO: <br> use [OSM](https://www.openstreetmap.org/#map=9/50.5501/26.5210) and shape attribute to find out which streets are included in specific parking regulation's blockface <br>

## _17_ _May_ _2022_ [Cleaning data + OSM](https://gitlab.kis.agh.edu.pl/data-engineering-2022/i12-parking-regulations-in-san-francisco/-/wikis/Cleaning-data---OSM)

DONE: 

general data cleaning which included: 
- removing useless columns (for example only null values or duplicated columns)
- removing rows with an empty regulation or shape value 
- changing regluations name into lower case 
- creating dictionary of regulation's name and it's shape

also started working with OSM:
- got the San Francisco DataFrame
- created GeoDataFrame based on our DataFrame 
- selected important attributes included in streets 
- joined these two DataSets 
- plotted regulations area

TO DO:
- deal with situations when a restriciton has more than one street - what can we do with these intersections
- think about machine learning - try to find out what can we get out of this merged data (regression, clustering maybe) or use speed limit attribute
<a/>   

## _31_ _May_ _2022_ Machine learning idea 

DONE:
- came up with an idea for machine learning - prediction of the regulation type basing on: the road type, days and hours when regulation is being applied, parking limit time
- dealed with _days_ column
- converted string values to numric

TO DO:
- analyze the intersections problem
- prepare data for machine learning 
- finally implement machine learning