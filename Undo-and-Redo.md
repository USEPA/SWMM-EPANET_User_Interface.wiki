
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
        # Undo section
        section.value.remove(new_item)
        self.list_objects()
        if hasattr(self, "model_layers"):
            self.model_layers.create_layers_from_project(self.project)