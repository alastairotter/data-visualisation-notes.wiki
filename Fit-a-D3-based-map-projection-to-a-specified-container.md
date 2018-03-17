Drawing maps in D3 can be both easy or hard. Easy, because drawing a map really only requires a geojson/topojson file and a few lines of code. For example, once you've created your SVG container and imported your geojson/topojson data, making a map is as easy as this: 
  
     var projection = d3.geoMercator()
         .scale( 1000 )
         .translate( [0,0] );

     var geoPath = d3.geoPath()
        .projection( projection );

In these few lines you set up your projection and then make your path creator. Obviously there are many more options available when doing these two steps but we've skipped those here. Once you set up your projection and your path creator, you can draw the map: 

     svg.append("path")
        .datum( data )
        .attr( "fill", "#ccc" )
        .attr( "d", geoPath );

The result is a crude but working map. Something like this: 

