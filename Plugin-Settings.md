# Plugin Settings

If you want to write your custom editor you have to define a few dependencies and extension inside of you plugin project:

- Open the plugin.xml and go into the Dependencies tab
    - Here you have to add a Dependency for 
        - org.eclipse.graphiti, 
        - org.eclipse.graphiti.ui, 
        - org.eclipse.graphiti.mm and 
        - org.eclipse.graphiti.pattern in case you want to use the IdPattern and IPattern constructs
    - the generation of the genmodel should also have added dependencies for org.rosi.testmodel.edit and org.rosi.testmodel
    - furthermore a dependency for org.eclipse.ui.ide should be there
- Go into the Extensions tab (Before adding this, look at the source code at the end, this adds this automatically)
    - Here you have to add an extension for
        - org.eclipse.ui.editors with the Testmodel Model Editor defined
        - org.eclipse.graphiti.ui.diagramTypeProviders with the testmodel.provider.FramedDiagramTypeProvider defined
        - org.eclipse.graphiti.ui.diagramTypes with the FRaMEDDiagramType defined
        - org.eclipse.graphiti.ui.imageProviders with the testmodel.provider.FramedImageProvider defined (for context images)
    - This extensions can be added in the plugin.xml tab too, an example configuration could look like this:

    <?xml version="1.0" encoding="UTF-8"?>
    <?eclipse version="3.0"?>
    
    <!--
    -->
    
    <plugin>
    
       <extension point="org.eclipse.ui.newWizards">
          <!-- @generated testmodel -->
          <category
                id="org.eclipse.emf.ecore.Wizard.category.ID"
                name="%_UI_Wizard_category"/>
          <wizard
                id="testmodel.presentation.TestmodelModelWizardID"
                name="%_UI_TestmodelModelWizard_label"
                class="testmodel.presentation.TestmodelModelWizard"
                category="org.eclipse.emf.ecore.Wizard.category.ID"
                icon="icons/full/obj16/TestmodelModelFile.gif">
             <description>%_UI_TestmodelModelWizard_description</description>
             <selection class="org.eclipse.core.resources.IResource"/>
          </wizard>
       </extension>
    
       <extension point="org.eclipse.ui.editors">
          <!-- @generated testmodel -->
          <editor
                id="testmodel.presentation.TestmodelEditorID"
                name="%_UI_TestmodelEditor_label"
                icon="icons/full/obj16/TestmodelModelFile.gif"
                extensions="testmodel"
                class="testmodel.presentation.TestmodelEditor"
                contributorClass="testmodel.presentation.TestmodelActionBarContributor">
          </editor>
       </extension>
       <extension
             point="org.eclipse.graphiti.ui.diagramTypeProviders">
          <diagramTypeProvider
                class="testmodel.provider.FramedDiagramTypeProvider"
                id="testmodel.provider.FramedDiagramTypeProvider"
                name="FramedDiagramTypeProvider">
                	<diagramType id="FRaMEDDiagramType" />
                	<imageProvider id="testmodel.provider.FramedImageProvider" />
          </diagramTypeProvider>
       </extension>
       <extension
             point="org.eclipse.graphiti.ui.diagramTypes">
          <diagramType
                id="FRaMEDDiagramType"
                name="FRaMED"
                type="FRaMEDDiagramType">
          </diagramType>
       </extension>
       <extension
             point="org.eclipse.graphiti.ui.imageProviders">
          <imageProvider
                class="testmodel.provider.FramedImageProvider"
                id="testmodel.provider.FramedImageProvider">
          </imageProvider>
       </extension>    
                       
    </plugin>          
                   