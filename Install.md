# Install

- install Eclipse Modeling Tools from the eclipse website (used neon.2 RELEASE 4.6.2 for this, but all other should be fine as well)
- start EMT and click Help -> Install Modeling Components -> Select Graphiti (Incubation) and Finish the installation
- checkout both projects
    - the org.rosi.testmodel for ecore and genmodel
    - the org.rosi.testmodel.editor for the graphiti source code
        - it contains generated code as well as hand written
- go into org.rosi.testmodel/model, doubleclick the testmodel.genmodel, right click the Testmodel Parent and "Generate All".
    - this generates the org.rosi.testmodel.edit and org.rosi.testmodel.tests
- right click the org.rosi.testmodel.editor, click run as and select "Eclipse Application"
    - this should open a runtime environment for the graphiti edition

In this runtime environment:
- File -> New -> Other -> Graphiti Example Diagram
    - you can now open the Graphiti perspective, as soon as eclipse asks for it, or do it by hand
- Rightclick into the src folder -> New -> Other -> Graphiti Example Diagram -> Select the FRaMEDDiagramType

In case you want to create your custom editor project, have a look at [Plugin Settings](https://github.com/roegnarak/YaTM-Graphiti/wiki/Plugin-Settings)