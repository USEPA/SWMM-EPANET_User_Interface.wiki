The current implementation creates a separate QGIS map layer for each different type of visual model object. This is managed by a small ModelLayers class which has SWMM and EPANET-specific variants. Here is an excerpt of the SWMM version:

    class ModelLayersSWMM(ModelLayers):
        def create_layers_from_project(self, project):
            addCoordinates = self.map_widget.addCoordinates
            addLinks = self.map_widget.addLinks

            # Add new layers containing objects from this project
            self.junctions = addCoordinates(project.junctions.value, "Junctions")
            self.outfalls = addCoordinates(project.outfalls.value, "Outfalls")
            self.dividers = addCoordinates(project.dividers.value, "Dividers")
            self.storage = addCoordinates(project.storage.value, "Storage Units")
            self.raingages = addCoordinates(project.raingages.value, "Rain Gages")
            self.labels = addCoordinates(project.labels.value, "Map Labels")
            coordinates = project.all_coordinates()
            self.pumps = addLinks(coordinates, project.pumps.value, "Pumps", "name", QColor('red'), 1)
            self.orifices = addLinks(coordinates, project.orifices.value, "Orifices", "name", QColor('green'), 1.5)
            self.outlets = addLinks(coordinates, project.outlets.value, "Outlets", "name", QColor('pink'), 2)
            self.weirs = addLinks(coordinates, project.weirs.value, "Weirs", "name", QColor('orange'), 2.5)
            self.conduits = addLinks(coordinates, project.conduits.value, "Conduits", "name", QColor('gray'), 3.5)
            self.subcatchments = self.map_widget.addPolygons(project.polygons.value, "Subcatchments")
            self.set_lists()

        def set_lists(self):
            self.nodes_layers = [self.junctions, self.outfalls, self.dividers, self.storage]
            self.links_layers = [self.pumps, self.orifices, self.outlets, self.weirs, self.conduits]
            self.all_layers = [self.raingages, self.labels, self.subcatchments]
            self.all_layers.extend(self.nodes_layers)
            self.all_layers.extend(self.links_layers)

This strategy maintains a 1:1 mapping between groups of model objects in the input and map layers and also has lists of similar layers like nodes_layers to make it convenient to iterate through all of the QGIS node layers and/or node features.

On the input side, different kinds of model nodes (or links) are very different from each other with different properties. On the output side, all nodes (or links) are more similar to each other since they all have the same output values available.

A redesign could be done that would group all nodes into one layer and all links into another layer. 