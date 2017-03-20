## GetSurfaceArea(self,modelNode)
The GetSurfaceArea function retrieves and returns the stored information inside the function parameter modelNode of type vtkMRMLModelNode.

## ShowTextureOnModel(self, modelNode, textureImageNode)
The ShowTextureOnModel function takes modelNode of type vtkMRMLModelNode and textureImageNode of type vtkMRMLVectorVolumeNode and renders the texture onto the 3D model, displaying a textured model in the slicer interface.

## MapRGBtoPoints(self, modelNode, textureImageNode)
The MapRGBtoPoint function takes modelNode of type vtkMRMLModelNode and textureImageNode of type vtkMRMLVectorVolumeNode, maps each 3D point in the model to the corresponding pixel of the texture image, recording the RGB value of the mapped pixel and adding the calculated values to the Node's polyData attribute.

## SegmentTriangles(self, modelNode, outputModelNode)
The SegmentTraianges function take modelNode and outputModelNode, both of type of type vtkMRMLModelNode. The function sends the data contained in the polyData attribute of modelNode to the machine learning classifier for segmentation. The output of the classifier is returned and saved as outputModelNode. 