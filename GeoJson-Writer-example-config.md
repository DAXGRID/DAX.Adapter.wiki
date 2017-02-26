# Example:
The following example read some features from a Mircosoft SQL Server Spatial database (ETRS 89 UTM 32N coordinates), and output it to a geojson file (WGS 84 coordinates).

    <TransformationConfig>
      <DataReader name="GIS" class="SQLReader">
        <Parameter name="ConnectionType" value="MSSQL"/>
        <Parameter name="SpatialType" value="Geometry"/>
        <Parameter name="SRID" value="25832"/>
        <Parameter name="SpatialColumnName" value="Shape"/>
        <Parameter name="ConnectionString" value="Data Source=gis;Initial Catalog=electricity;Integrated Security=true"/>

        <DataSetSpecification name="Cables" class="SQLQuery">
          <SQL>
                  <![CDATA[
                  SELECT
                     shape
                    ,GlobalId as mRID,
                    ,VoltageLevel
                    ,Name
                    ,Type
                  FROM
                     dbo.cables
                  ]]>
          </SQL>
        </DataSetSpecification>
      </DataReader>

      <DataWriter name="GeoJson" assembly="DAX.IO" class="GeoJsonWriter">
        <Parameter name="OutputFolder" value="c:\temp\geojson"/>

        <Parameter name="SourceCS">
          <![CDATA[
           PROJCS["ETRS89 / UTM zone 32N",GEOGCS["ETRS89",DATUM["European_Terrestrial_Reference_System_1989",SPHEROID["GRS 1980",6378137,298.257222101,AUTHORITY["EPSG","7019"]],AUTHORITY["EPSG","6258"]],PRIMEM["Greenwich",0,AUTHORITY["EPSG","8901"]],UNIT["degree",0.01745329251994328,AUTHORITY["EPSG","9122"]],AUTHORITY["EPSG","4258"]],UNIT["metre",1,AUTHORITY["EPSG","9001"]],PROJECTION["Transverse_Mercator"],PARAMETER["latitude_of_origin",0],PARAMETER["central_meridian",9],PARAMETER["scale_factor",0.9996],PARAMETER["false_easting",500000],PARAMETER["false_northing",0],AUTHORITY["EPSG","25832"],AXIS["Easting",EAST],AXIS["Northing",NORTH]]
          ]]>
        </Parameter>

        <Parameter name="TargetCS">
          <![CDATA[
            GEOGCS["GCS_WGS_1984",DATUM["WGS_1984",SPHEROID["WGS_1984",6378137,298.257223563]],PRIMEM["Greenwich",0],UNIT["Degree",0.017453292519943295]]
          ]]>
        </Parameter>

     </DataWriter>
    
      <TransformationSpecification name="test" class="SimpleTransformer" dataReader="GIS" dataWriter="GeoJson">
         <DataSetMapping inputDataSet="Cables" outputDataSet="ACLineSegment" autoMapping="true"/>
      </TransformationSpecification>

    </TransformationConfig>

# Parameters
## OutputFolder
One geojson file per dataset mapping will be generated and placed in this folder.
If you don't specify this parameter, the geojson files will be placed in the programs startup directory.

