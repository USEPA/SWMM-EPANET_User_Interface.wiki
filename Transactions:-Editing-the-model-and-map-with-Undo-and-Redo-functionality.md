Some editing operations affect both the core model elements and the visual objects displayed on the map. These operations include adding and removing visual objects from the model and changing the coordinates of an object (moving it.)

We have identified David Townshend's Undo Framework for Python as a promising building block of these operations: https://bitbucket.org/aquavitae/undo Documentation of how this framework is used can be found at: http://undo.readthedocs.io/en/latest/

A first draft implementation of an "undoable" add_item operation appears below. This method starts with the decorator "@undoable" to identify it to the framework. The method adds a new item to the appropriate project section, refreshes the list of items displayed on the main form, refreshes the map, then "yield" tells it the operation in complete and gives it a label for ease of identifying operations in the undo queue. Code after the "yield" is run only when an "undo" is requested.

    @undoable
    def add_item(self, new_item, section_name):
        section = self.project.find_section(section_name)
        if len(section.value) == 0:
            section.value = list(new_item)
        else:
            section.value.append(new_item)
        self.list_objects()  # Refresh the list of items on the form
        if hasattr(self, "model_layers"):
            self.model_layers.create_layers_from_project(self.project)
        yield "Add " + str(new_item)

        # Code after yield is run when stack.undo() is called
        section.value.remove(new_item)
        self.list_objects()
        if hasattr(self, "model_layers"):
            self.model_layers.create_layers_from_project(self.project)

In this first draft, the entire map is rebuilt during each operation. An optimization would be to rebuild only the layer or item that has been affected. A simplification might be removing the requirement to specify which model section is affected since we could figure that out from the type of the item being added or deleted.

Deleting an item from the model and from the map is a similar operation:

    @undoable
    def delete_item(self, item, section_name):
        section = self.project.find_section(section_name)
        section.value.remove(item)

        self.list_objects()
        if hasattr(self, "model_layers"):
            self.model_layers.create_layers_from_project(self.project)
        yield "Remove " + str(item)

        # Code after yield is run when stack.undo() is called
        section.value.append(item)
        self.list_objects()
        if hasattr(self, "model_layers"):
            self.model_layers.create_layers_from_project(self.project)

Moving an item or editing other aspects of it can be handled similarly.

It would be possible to use the QGIS undo framework in some limited situations, but it is limited to keeping track of edits to one layer and is not easy to synchronize with edits to model elements. It seems more straightforward to use the approach described above.