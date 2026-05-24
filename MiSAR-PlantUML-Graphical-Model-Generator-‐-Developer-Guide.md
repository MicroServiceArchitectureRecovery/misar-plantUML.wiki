# MiSAR PlantUML Graphical Model Generator - Developer Guide

This document explains the internal structure of the MiSAR PlantUML Graphical Model Generator, also called the GMG.

The GMG is the visualisation layer of the MiSAR toolset. It takes a MiSAR PIM model and generates:

- PlantUML source files
- PNG diagrams
- SVG diagrams
- architecture-level Excel metrics
- microservice-level Excel metrics
- infrastructure pattern category reports

This document is written for developers and contributors. It assumes knowledge of Java, Swing, EMF, PlantUML, and basic model-driven engineering concepts.

---

## 1. Position of GMG in the MiSAR workflow

The wider MiSAR workflow is:

```text
Source system
    -> Parser
    -> PSM model
    -> QVTo Transformation Engine
    -> PIM model
    -> Graphical Model Generator
    -> UML diagrams and metrics

```

The GMG does not parse source code directly.

The GMG expects a valid MiSAR PIM model file. In practice, this is normally an `.xmi` file generated from the Transformation Engine target folder. Older versions of the tool may also refer to `.PIM` files, but these are effectively XMI-based MiSAR PIM model files.

A PSM `.xmi` file is not valid input for the GMG.

----------

## 2. Repository structure

The project is an Eclipse Java project. It is not currently Maven or Gradle based.

Typical structure:

```text
misar-plantUML/
├── src/
│   ├── CounterClass/
│   ├── FileLoad/
│   ├── MainDriver/
│   ├── MainFrame/
│   ├── MicroserviceObject/
│   ├── outputDrivers/
│   ├── PIM/
│   ├── TempObject/
│   └── UMLtranslator/
├── img/
├── Resources/
│   └── Dependencies/
├── Runnable Jar File/
├── PIM.ecore
├── Pim.genmodel
├── plugin.xml
├── plugin.properties
├── build.properties
├── .classpath
└── .project

```

The important source packages are:

```text
MainFrame          Swing GUI.
MainDriver         Runtime coordinator and action dispatcher.
FileLoad           EMF model loading and PIM-to-domain conversion.
MicroserviceObject Internal domain model used by the visualiser.
UMLtranslator      PlantUML source generation.
outputDrivers      PNG, SVG, PlantUML file and Excel output.
CounterClass       Static architecture metric counters.
PIM                EMF-generated PIM model classes.
TempObject         Small temporary helper objects.

```

----------

## 3. Build model

This project is currently a plain Eclipse Java project.

There is no `pom.xml` or `build.gradle`.

Dependencies are committed as JAR files under:

```text
Resources/Dependencies/

```

Known dependencies include:

```text
PlantUML
Apache POI
Eclipse EMF
JGoodies

```

The project also has some JARs at the root level, such as:

```text
jgoodies-common-1.8.0.jar
jgoodies-forms-1.8.0.jar

```

The GitHub Actions workflow builds the runnable JAR manually with `javac`, then packages a fat JAR using `jar`.

----------

## 4. Runtime entry points

### 4.1 GUI entry point

The main GUI entry point is:

```java
MainFrame.MainFrame

```

This opens the Swing application.

The user can then:

-   select a MiSAR PIM model
    
-   select an output folder
    
-   export architecture diagrams
    
-   export dependency diagrams
    
-   export microservice-specific diagrams
    
-   export Excel metrics
    

### 4.2 Main driver

The runtime coordinator is:

```java
MainDriver.main

```

The class name is lowercase because the original class is named `main`.

This class owns the application-level state:

```java
private static MicroserviceObject microserviceObject;
static List<MicroservicesArchitecture> microservicesArchitecturesTest;
static String outPut;
static String umldrawSourcePath;
static String umldrawOutputPath;
static String selectedMicroservice;
static String UmldrawOutput;
private static boolean generate;

```

Important methods include:

```java
setUmldraw(String input)
getUmldraw()

setOutpath(String input)
getOutputPath()

setMicroservice(String input)
getMicroservice()

main(String[] args)

getMicroservices()
getMicroserviceData()

```

Diagram/export dispatcher methods include:

```java
MicroservicesArchitectureViewDriverPNG()
MicroservicesArchitectureViewDriverSVG()
MicroservicesArchitectureViewDriverFile()

DepdedancyViewDriverPNG()
DepdedancyViewDriverSVG()
DepdedancyViewDriverFile()

MicroservoceViewPNG()
MicroservoceViewSVG()
MicroservoceViewFile()

MicroDepedancyViewPNG()
MicroDepedancyViewSVG()
MicroDepedancyViewFile()

excellSheet()
excellSheetMicroLvele()

```

Note the historical spelling issues:

```text
Depdedancy
Microservoce
excellSheet
microserviceWriteToExcell

```

These names should not be casually renamed unless all call sites and GUI bindings are updated.

----------

## 5. GUI package

Package:

```java
MainFrame

```

Main class:

```java
MainFrame.MainFrame

```

The GUI is written in Swing.

The current GUI responsibilities are:

-   render the application frame
    
-   allow the user to choose a MiSAR PIM file
    
-   allow the user to choose an output folder
    
-   show the selected PIM path
    
-   show the selected output folder path
    
-   load the PIM through `MainDriver.main`
    
-   populate the microservice combo box
    
-   call the relevant export methods from `MainDriver.main`
    

The GUI should keep separate fields for:

```java
txtPimFile
txtOutputFolder

```

These must not share state.

The PIM selector should only accept:

```text
.xmi
.pim

```

The output selector should use:

```java
JFileChooser.DIRECTORIES_ONLY

```

A common bug in this area is updating the output folder path internally but not showing it in the GUI. Another common bug is accidentally replacing the PIM field text with the output folder field text.

----------

## 6. File loading package

Package:

```java
FileLoad

```

### 6.1 EMFModelLoad

This class loads the MiSAR PIM model from disk.

It is responsible for:

-   registering EMF resource factories
    
-   loading `.xmi` and `.pim` files
    
-   returning a `RootPIM` instance
    
-   failing if the selected file is not a valid MiSAR PIM
    

The GMG expects a PIM model, not a PSM model.

If the user selects a PSM `.xmi`, the loader may throw an EMF exception or fail to resolve expected PIM structures.

The GUI should present this error clearly:

```text
Please select a valid .xmi file which represents a MiSAR PIM Model.

You may have selected a .xmi PSM file.
PIM Model files are generated in the target folder of the TransformationEngine.

```

### 6.2 MainDataLoadDriver

This class converts EMF PIM objects into the GMG internal model.

It reads objects such as:

```java
RootPIM
MicroserviceArchitecture
Microservice
FunctionalMicroservice
InfrastructureMicroservice
Container
InfrastructurePatternComponent
InfrastructureClientComponent
InfrastructureServerComponent
ServiceInterface
Endpoint
QueueListener
ServiceDependency
ServiceOperation
ServiceMessage

```

and maps them to internal classes under:

```java
MicroserviceObject

```

This is where most metrics are incremented.

If counters start multiplying after loading multiple models in the same application session, the issue is usually that static counters were not reset before this conversion step.

----------

## 7. Internal domain model

Package:

```java
MicroserviceObject

```

The GMG does not generate diagrams directly from the EMF PIM classes.

Instead, it converts the PIM into a simpler internal domain model. The UML generator classes then use this internal representation.

### 7.1 MicroserviceObject

Represents one recovered service or architecture element.

Important fields:

```java
private String microserviceName;
private ArrayList<PatternComponentstObject> components;
private ArrayList<DependencyencyClass> dependencies;
private ArrayList<MessagesObject> messages;
private String serviceInterface;
private String container;

```

It also stores per-microservice counters:

```java
private int endPointCounter;
private int queuelistenersCounter;
private int messageCounter;
private int patternComponentstObjectCounter;
private int infrastructureServerCOmponentsCounter;
private int InfrastructureCLientComponentCounter;
private int serviceDependenciesCounter;
private int serviceInterfaceCounter;
private int serviceOpertionCounter;

```

Important methods:

```java
getMicroserviceName()
getMicroserviceNameWithoutSpace()
getMicroserviceNameWitUnderscore()
getComponents()
getDepdendency()
getMessages()
getContainer()
getInterface()
getType()
getColor()

```

`getType()` returns:

```java
"Microservice"

```

Subclasses or converted instances may represent functional or infrastructure microservices differently depending on the mapping.

The method:

```java
getMicroserviceNameWitUnderscore()

```

is important for PlantUML aliases. Raw names with hyphens can break PlantUML if used directly as aliases.

### 7.2 PatternComponentstObject

Represents infrastructure pattern components extracted from the PIM.

It normally stores:

-   category
    
-   type
    
-   technology
    
-   environment
    
-   readable category label
    

This is used in:

-   architecture views
    
-   microservice views
    
-   Excel Pattern Categories sheet
    
-   Excel Category Summary sheet
    

### 7.3 DependencyencyClass

Represents a service dependency.

Important information usually includes:

```java
providerName
providerDestination
consumerOperation
environment
isWrappedByCircuitBreaker

```

Provider destination examples:

```text
Endpoint[RequestURI:GET /query-side-blog/default]
QueueListener[QueueName:some-queue]

```

The dependency view generator must not render internal aliases like `p1`, `p2`, `q1` as user-visible dependency nodes.

----------

## 8. PlantUML generation package

Package:

```java
UMLtranslator

```

This package is the core of the GMG.

It converts internal `MicroservicesArchitecture` and `MicroserviceObject` data into PlantUML source strings.

The output drivers then render the PlantUML string to PNG, SVG, or text.

----------

## 9. PlantUML safety rules

Future contributors should follow these rules.

### 9.1 Do not use raw names as PlantUML aliases

Bad:

```plantuml
component my-rabbit
query_side_blog --> my-rabbit

```

Good:

```plantuml
component "my-rabbit" as my_rabbit
query_side_blog --> my_rabbit

```

Use a helper like:

```java
private static String toPlantUmlId(String value) {
    if (value == null || value.trim().isEmpty()) {
        return "unknown";
    }

    return value.trim().replaceAll("[^a-zA-Z0-9_]", "_");
}

```

### 9.2 Keep display labels separate from aliases

PlantUML alias:

```text
query_side_blog

```

Display label:

```text
query-side-blog

```

Never assume the display label is safe as an identifier.

### 9.3 Avoid visible technical placeholders

Do not show these to users:

```text
p1
p2
p3
q1
q2

```

These are internal aliases only.

If endpoint details need to be visible, put them in:

-   arrow labels
    
-   notes
    
-   legends
    
-   component labels
    

### 9.4 Do not overload architecture-wide diagrams

The architecture dependency view can easily become unreadable if every endpoint is rendered as its own box.

For large systems such as TrainTicket, the dependency view should show:

```text
service -> service

```

and use a legend for details:

```text
D1 | source | target | dependency / endpoint details
D2 | source | target | dependency / endpoint details

```

### 9.5 SVG and PNG behave differently

SVG often looks acceptable even when PNG becomes too wide or unreadable.

If PNG is too wide, check for:

-   too many internal dependency boxes
    
-   long endpoint labels in the diagram body
    
-   `ortho` line routing with many crossing edges
    
-   raw internal nodes such as ports
    
-   repeated duplicate dependency edges
    

----------

## 10. ArchitectureViewDriver

Class:

```java
UMLtranslator.ArchitectureViewDriver

```

Purpose:

Generates the high-level architecture view.

Typical output:

-   frame for the architecture
    
-   folder or package per container
    
-   component per microservice
    
-   infrastructure pattern categories inside microservices
    

This view is mainly structural.

It is not intended to show every service dependency.

Important method:

```java
public static String MicroserviceViewDriver(List<MicroservicesArchitecture> microservicesArchitectures)

```

The method name is historical. It actually generates the architecture-level view.

Important design notes:

-   Microservice names should be quoted for display.
    
-   PlantUML aliases should be sanitised.
    
-   Pattern category labels should be readable.
    
-   The view should not become a dependency graph.
    

----------

## 11. DepdedancyViewDriver

Class:

```java
UMLtranslator.DepdedancyViewDriver

```

Purpose:

Generates the architecture-wide dependency view.

The name contains a typo and should be treated carefully.

This view originally generated many `portin` and `queue` elements. That caused diagrams to become extremely wide and visually noisy.

The improved design should use:

```text
service box -> service box

```

and a legend for details.

Example concept:

```plantuml
query_side_blog -[#e60e20]-> configserver : D1
query_side_blog -[#e60e20]-> registry : D2
query_side_blog -[#e60e20]-> authserver : D3

legend bottom
|= ID |= Source |= Target |= Dependency / Endpoint details |
| D1 | query-side-blog | configserver | Endpoint: GET /query-side-blog/default |
| D2 | query-side-blog | registry | Endpoint: POST /eureka/v2/apps/query-side-blog |
| D3 | query-side-blog | authserver | Endpoint: GET /uaa/oauth/token |
endlegend

```

This is the preferred design for large architectures.

Reasoning:

-   Developers can trace each edge through the legend.
    
-   Business users can still understand the main topology.
    
-   PNG output remains more readable.
    
-   Long endpoint names do not destroy layout.
    
-   Duplicated or repeated dependencies can be grouped.
    

Recommended legend header:

```text
Dependency / Endpoint details

```

not just:

```text
Dependency details

```

because some entries are actual endpoints, not conceptual dependencies.

----------

## 12. MicroserviceView

Class:

```java
UMLtranslator.MicroserviceView

```

Purpose:

Generates a focused view for one selected microservice.

This view should show:

-   selected microservice
    
-   type
    
-   interface information
    
-   infrastructure pattern components
    
-   category labels
    

Important method:

```java
public static String MicroserviceViewDriver(
    List<MicroservicesArchitecture> microservicesArchitectures,
    String selectedMicroservice
)

```

The current design adds infrastructure pattern components using:

```java
AddInfrastructurePatternPomponentObject(...)

```

Historical typo:

```text
Pomponent

```

Future contributors should be careful before renaming it.

Pattern category labels should be displayed in readable form.

Example:

```text
Category: Web Security
Category: Registry And Discovery
Category: Application Metrics Logging

```

rather than raw enum strings.

----------

## 13. MicroDepedancyView

Class:

```java
UMLtranslator.MicroDepedancyView

```

Purpose:

Generates a dependency view for one selected microservice.

The view should answer:

```text
What does this microservice depend on?

```

It should show:

-   selected microservice
    
-   provider microservices if they exist in the PIM
    
-   external dependencies if they do not exist as microservices
    
-   endpoint or queue details in a readable way
    

Known issue fixed:

Older versions rendered output such as:

```text
p1
p2
p3

```

These were internal aliases and not meaningful to users.

Current preferred behaviour:

-   If the provider exists as a microservice, render it as a box.
    
-   If the provider does not exist in the PIM, show it as an external dependency note.
    
-   Use arrow labels or notes for endpoint details.
    
-   Do not create fake microservice boxes for unknown dependencies.
    

Example:

```plantuml
component "query-side-blog" as query_side_blog <<FunctionalMicroservice>>
component "configserver" as configserver <<InfrastructureMicroservice>>
component "registry" as registry <<InfrastructureMicroservice>>

query_side_blog -[#e60e20]-> configserver : Endpoint: GET /query-side-blog/default
query_side_blog -[#e60e20]-> registry : Endpoint: POST /eureka/v2/apps/query-side-blog

note right of query_side_blog
External dependencies
- my mongo
end note

```

----------

## 14. Output drivers

Package:

```java
outputDrivers

```

This package writes PlantUML, diagrams and Excel outputs to disk.

### 14.1 PNGdriver

Responsible for rendering PlantUML source to PNG.

Typical responsibilities:

-   receive PlantUML source
    
-   receive output file base name
    
-   use PlantUML API
    
-   write `.png` file to the selected output directory
    

PNG rendering may expose layout issues that SVG does not.

### 14.2 SVGdriver

Responsible for rendering PlantUML source to SVG.

SVG is generally more scalable and easier to inspect.

If SVG is correct but PNG is unreadable, the issue is usually diagram layout density rather than syntax.

### 14.3 FileOutputDriver

Responsible for writing PlantUML source text.

This is useful for debugging because developers can paste the generated source into PlantUML directly.

### 14.4 WriteDataToExcel

Responsible for architecture-level Excel output.

Expected sheets:

```text
Architecture Metrics
Pattern Categories
Category Summary

```

The `Architecture Metrics` sheet stores core counters.

The `Pattern Categories` sheet stores detailed rows grouped by:

```text
microservice
component type
category
count

```

The `Category Summary` sheet stores aggregate category totals.

### 14.5 microserviceWriteToExcell

Responsible for microservice-level Excel output.

This should focus on the selected microservice.

The spelling is historical.

----------

## 15. Excel output design

### 15.1 Architecture Metrics

Expected high-level counters:

```text
Architecture Name
Microservice
Functional Microservice
Infrastructure Microservice
Container
Infrastructure Pattern Component
Server Component
Client Component
Service Dependency
Service Interface
End Point
Queue Listener
Service Operation
Service Message

```

Important:

Metric counters must reset when a new PIM is loaded.

If a user loads multiple PIM files in the same application session and exports Excel after each load, the second export must not include counts from the first model.

### 15.2 Pattern Categories

This sheet exists because category information became too large and unreadable inside the first sheet.

Recommended columns:

```text
Microservice
Component Type
Category
Occurrences

```

`Occurrences` is clearer than `Count`.

A value of `1` means:

```text
One matching component exists for that microservice, component type and category grouping.

```

It is not an ID and not a boolean value.

### 15.3 Category Summary

This sheet aggregates categories across the whole architecture.

Recommended columns:

```text
Component Type
Category
Total Count

```

This is useful for quickly seeing how many times a pattern category appears overall.

----------

## 16. Counter reset behaviour

Package:

```java
CounterClass

```

Static counters are used to calculate architecture metrics.

This makes reset behaviour critical.

Before processing a new PIM, call:

```java
counterClass.resetCounters();

```

Also clear/reassign model lists such as:

```java
microservicesArchitecturesTest.clear();

```

or replace them safely.

Bug pattern:

```text
Load PIM A -> counts are correct
Load PIM B in same session -> counts become A + B

```

Fix pattern:

```java
microservicesArchitecturesTest.clear();
counterClass.resetCounters();

microservicesArchitecturesTest =
    MainDataLoadDriver.createMicroservicesArchitecture(mA);

```

----------

## 17. Output file naming

Generated output filenames must be unique enough to avoid overwriting.

Bad:

```text
MicroCompany.png
MicroCompany.svg
api-gateway.png

```

These can overwrite different views.

Good:

```text
MicroCompany-architecture-view.png
MicroCompany-dependency-view.png
api-gateway-microservice-view.png
api-gateway-micro-dependency-view.png

```

Recommended helper:

```java
private static String buildDiagramName(String baseName, String viewName) {
    String safeBaseName = baseName == null || baseName.trim().isEmpty()
            ? "misar-model"
            : baseName.trim();

    String safeViewName = viewName == null || viewName.trim().isEmpty()
            ? "diagram"
            : viewName.trim();

    return safeBaseName + "-" + safeViewName;
}

```

This should be used in `MainDriver.main` when calling output drivers.

----------

## 18. Output folder handling

The selected output folder should be stored in:

```java
umldrawOutputPath

```

and visible in the GUI.

Rules:

-   Do not hardcode Windows paths.
    
-   Do not default to `C:\Users\Public\Documents`.
    
-   Do not silently ignore the selected output folder.
    
-   Show the selected folder in the GUI.
    
-   Validate that it is a directory.
    
-   Ideally validate write permissions.
    

Preferred default:

```java
Paths.get(System.getProperty("user.home")).toString()

```

or a platform-specific documents folder if implemented safely.

----------

## 19. Valid and invalid input files

Valid GMG input:

```text
MiSAR PIM .xmi
MiSAR PIM .PIM

```

Invalid GMG input:

```text
PSM .xmi
random XML file
random XMI file
empty file
source code files
folders

```

The GUI should not claim every `.xmi` is valid.

The error should explain the PIM/PSM distinction.

----------

## 20. Known naming issues

Some class and method names have historical typos.

Examples:

```text
DepdedancyViewDriver
MicroDepedancyView
DependencyencyClass
PatternComponentstObject
microserviceWriteToExcell
MicroservoceViewPNG
excellSheetMicroLvele

```

Do not rename these casually.

Renaming them would require:

-   updating all imports
    
-   updating all GUI actions
    
-   updating tests
    
-   updating scripts
    
-   updating documentation
    
-   checking binary compatibility if external users call these classes
    

If refactoring is planned, do it in a dedicated PR.

----------

## 21. Testing strategy

The project should have integration tests around behaviour rather than only small unit tests.

Recommended test areas:

### 21.1 PIM loading

Test:

```text
valid PIM loads
PSM XMI is rejected
random XML/XMI is rejected
empty file is rejected

```

### 21.2 Microservice extraction

Test known files:

```text
MicroCompany -> 11 microservices
TrainTicket -> 69 microservices

```

Also test that expected microservice names are present.

### 21.3 PlantUML validity

Generate each view and pass the PlantUML string into PlantUML renderer.

Test:

```text
ArchitectureViewDriver output is valid PlantUML
DepdedancyViewDriver output is valid PlantUML
MicroserviceView output is valid PlantUML
MicroDepedancyView output is valid PlantUML

```

Also test no raw broken aliases appear:

```text
->my-rabbit
portin p
queue q

```

### 21.4 Output generation

Test:

```text
PNG file generated
SVG file generated
PlantUML text file generated
files are non-empty
filenames are unique
output goes to selected output folder

```

### 21.5 Excel generation

Test:

```text
Architecture Metrics sheet exists
Pattern Categories sheet exists
Category Summary sheet exists
expected counts are present
repeated model loading does not multiply counters

```

### 21.6 GUI-adjacent validation

Avoid full Swing GUI tests at first.

Instead test helper methods:

```text
valid output folder
invalid output folder
safe filename generation
PlantUML alias sanitisation

```

----------

## 22. JUnit setup for Eclipse project

Because this is not Maven, tests can be added manually.

Suggested structure:

```text
test/
└── UMLtranslator/
    └── MiSARVisualiserIntegrationTest.java

test-resources/
├── architecture-microcompany.xmi
├── architecture-trainticket.xmi
├── wrong-psm.xmi
└── random-file.xmi

```

In Eclipse:

```text
Right click project
Properties
Java Build Path
Source
Add Folder
Select test
Apply and Close

```

Then add JUnit:

```text
Java Build Path
Libraries
Add Library
JUnit
JUnit 5

```

The test file path and package must match.

If the file is here:

```text
test/UMLtranslator/MiSARVisualiserIntegrationTest.java

```

the first line must be:

```java
package UMLtranslator;

```

----------

## 23. Javadoc style guide

Add Javadoc to public classes and public methods that are used across packages.

Avoid pointless comments like:

```java
// This gets the name

```

Prefer comments explaining behaviour, assumptions, side effects and invariants.

Good example:

```java
/**
 * Generates the architecture-wide dependency view from the recovered MiSAR model.
 *
 * <p>The diagram intentionally connects microservice components using short dependency
 * identifiers such as D1 and D2. Full dependency and endpoint details are written to
 * a PlantUML legend to keep PNG exports readable for large systems.</p>
 *
 * @param microservicesArchitecturesTest recovered architecture model converted from the PIM
 * @return PlantUML source representing the architecture dependency view
 */
public static String MicroserviceViewDriver(List<MicroservicesArchitecture> microservicesArchitecturesTest) {
    ...
}

```

Good class-level Javadoc:

```java
/**
 * Converts recovered MiSAR architecture objects into a PlantUML dependency view.
 *
 * <p>This class focuses on the architecture-wide dependency graph. It should not
 * render every endpoint as an inner component because that produces unreadable PNG
 * diagrams for large systems such as TrainTicket.</p>
 */
public class DepdedancyViewDriver {
    ...
}

```

----------

## 24. Suggested classes for Javadoc first

Prioritise these:

```text
MainDriver.main
MainFrame.MainFrame

FileLoad.EMFModelLoad
FileLoad.MainDataLoadDriver

UMLtranslator.ArchitectureViewDriver
UMLtranslator.DepdedancyViewDriver
UMLtranslator.MicroserviceView
UMLtranslator.MicroDepedancyView

outputDrivers.PNGdriver
outputDrivers.SVGdriver
outputDrivers.FileOutputDriver
outputDrivers.WriteDataToExcel
outputDrivers.microserviceWriteToExcell

MicroserviceObject.MicroserviceObject
MicroserviceObject.DependencyencyClass
MicroserviceObject.PatternComponentstObject
MicroserviceObject.MicroservicesArchitecture

```

Do not spend time manually documenting every generated `PIM` class unless modifying the EMF model.

----------

## 25. Generating Javadoc manually

Because the project is not Maven based, use a shell script.

Example:

```bash
#!/usr/bin/env bash
set -euo pipefail

rm -rf docs/api
mkdir -p docs/api

CLASSPATH="$(find Resources/Dependencies -name '*.jar' | paste -sd: -):jgoodies-common-1.8.0.jar:jgoodies-forms-1.8.0.jar"

javadoc \
  -encoding UTF-8 \
  -charset UTF-8 \
  -classpath "$CLASSPATH" \
  -sourcepath src \
  -d docs/api \
  $(find src -name "*.java")

```

Suggested path:

```text
scripts/generate-javadocs.sh

```

On Windows, a separate `.bat` file may be needed.

----------

## 26. Contribution guidance

When contributing to GMG:

1.  Use a separate branch.
    
2.  Keep GUI changes separate from output generation changes.
    
3.  Keep model-loading changes separate from PlantUML layout changes.
    
4.  Test with at least:
    
    -   MicroCompany
        
    -   TrainTicket
        
    -   MusicStore if available or any open-source, non-java project
        
5.  Generate both PNG and SVG.
    
6.  Open the generated PlantUML source if PNG fails.
    
7.  Check Excel sheets after loading multiple PIM files in the same session.
    
8.  Avoid hardcoded operating system paths.
    
9.  Avoid adding new static state unless it is reset between model loads.
    
10.  Document any PlantUML layout design decision in Javadoc.
    

----------

## 27. Common failure modes

### 27.1 PlantUML syntax error with hyphenated names

Cause:

```text
Raw hyphenated service name used as alias.

```

Fix:

```text
Use quoted display label and safe alias.

```

### 27.2 PNG too wide but SVG looks fine

Cause:

```text
Too many internal components or long labels in diagram body.

```

Fix:

```text
Move details into a legend or notes.

```

### 27.3 Excel counts multiply

Cause:

```text
Static counters not reset when loading a new PIM.

```

Fix:

```text
Call resetCounters() before model conversion.

```

### 27.4 Output folder selected but not visible

Cause:

```text
GUI field not updated after JFileChooser returns.

```

Fix:

```text
Update txtOutputFolder and tooltip after selection.

```

### 27.5 PIM file selected but path disappears

Cause:

```text
PIM and output folder fields share state or wrong text field is updated.

```

Fix:

```text
Use separate txtPimFile and txtOutputFolder.

```

### 27.6 New PIM enum fails to load

Cause:

```text
PIM file contains enum literal not present in generated EMF code.

```

Fix:

```text
Update PIM.ecore, Pim.genmodel and generated enum classes.

```

----------

## 28. Recommended future refactors

These are not urgent, but would improve maintainability.

### 28.1 Move away from static state

`MainDriver.main` currently holds application state in static fields.

A cleaner design would introduce:

```java
GmgApplicationContext
DiagramGenerationService
ExcelExportService
ModelLoadService

```

This would make testing easier.

### 28.2 Introduce output writer interfaces

Example:

```java
public interface DiagramOutputWriter {
    void write(String plantUmlSource, Path outputPath);
}

```

Implementations:

```java
PngDiagramOutputWriter
SvgDiagramOutputWriter
PlantUmlSourceOutputWriter

```

### 28.3 Use Maven or Gradle

This would simplify:

-   dependencies
    
-   CI
    
-   JUnit tests
    
-   Javadocs
    
-   fat JAR generation
    
-   release packaging
    

### 28.4 Replace Swing absolute positioning

Current GUI uses `null` layout and absolute bounds.

A more maintainable approach would use:

```text
BorderLayout
GridBagLayout
MigLayout

```

or a JavaFX rewrite if the UI is modernised.

### 28.5 Centralise PlantUML helpers

Several classes need helpers like:

```java
toPlantUmlId()
escapePlantUmlText()
formatProviderDestination()

```

These should live in a shared utility class, for example:

```java
UMLtranslator.PlantUmlText

```

----------

## 29. Summary for future developers

The GMG is a Java Swing and PlantUML-based visualiser for MiSAR PIM models.

The key flow is:

```text
PIM XMI
  -> EMFModelLoad
  -> MainDataLoadDriver
  -> MicroserviceObject model
  -> UMLtranslator
  -> outputDrivers
  -> PNG / SVG / PlantUML / Excel

```

Most bugs in this project come from one of four areas:

```text
1. invalid or unexpected PIM/XMI structure
2. static counters or static lists not reset
3. unsafe PlantUML aliases
4. diagrams becoming too dense for PNG rendering