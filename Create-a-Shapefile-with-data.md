Example for creating a Shapefile from scratch; somewhat similar to http://pcjericks.github.io/py-gdalogr-cookbook/vector_layers.html#create-a-new-shapefile-and-add-data. Note that this code should work for most other drivers that support writing as well.

```ruby
require 'ffi-gdal'
require 'ogr/driver'
require 'fileutils'

shapefile_dir = 'my_shape'

# Delete the directory before trying to create it
FileUtils.rm_rf(shapefile_dir)

# Get the driver
driver = OGR::Driver.by_name 'ESRI Shapefile'

# Create the datasource 
data_source = driver.create_data_source(shapefile_dir)

# Create the layer using a specific type of geometry
layer = data_source.create_layer('my_layer', geometry_type: :wkbMultiPolygon)

# Define the first field
zone_num_field_def = OGR::FieldDefinition.new 'ZONE', :OFTInteger
layer.create_field(zone_num_field_def)

# Create a feature using the layer's feature definition. That feature definition
# contains the field definition that we just added to it.
feature = OGR::Feature.new(layer.feature_definition)

# Set field 0's value to some integer (i.e. the same type we created the field
# definition with.
feature.set_field_integer(0, 123)

# Add a geometry to the feature using the same type we created the layer with.
feature.geometry = OGR::Geometry.create_from_wkt(
  'MULTIPOLYGON(((1 1,5 1,5 5,1 5,1 1),(2 2, 3 2, 3 3, 2 3,2 2)),((3 3,6 2,6 4,3 3)))'
)

# Add the feature to the layer.
layer.create_feature(feature)

# Close the data source to flush to disk.
data_source.close
```