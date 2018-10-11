The Layout is seperated into 2 different files (.xml and .xml.xml).

.xml
The .xml files contains information about the tree structure. This includes feature information like name, abstract, mandatory, description and their heritage. It also includes wether constraints, redundancies or tautologies exist.

.xml.xml
You can find the .xml.xml file in the hidden folder .featureide/model.xml of the current project. It contains information about the layout of the model, including "chosenLayoutAlgorithm", if a horizontal layout is used and which features are collapsed.
If the .xml.xml file does not exist, it creates the file, uses the left-to-right layout and adjusts the model size to editor size (class FeatureModelEditor). 