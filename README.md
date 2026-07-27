# LLM Niagara Workflow

The Niagara particle system in Unreal is a node-based coding system. Unlike typical coding languages, LLMs have no read or write access to node-based systems by default. If you have ever tried to ask an LLM to assist with a node-based tool such as TouchDesigner or Unreal Shader Graph in the typical vibe-coding fashion, you know it is a challenging process. Asking for step-by-step instructions or taking screenshots and feeding them into an LLM makes sense, but it requires painful manual work, provides only limited information, and can introduce errors when the LLM has limited knowledge of the nodes.

The same is true for Niagara. Therefore, I am providing a workflow in which LLMs can read all the code and write the core parts. This article was written for Unreal 5.7.2, but if Niagara's structure does not change too much, it should remain up to date.

## Reference Package

- Exporter script: `niagara_export.py`
- Example export output: `assets/exports/NS_Fountain.t3d` and `assets/exports/NS_Fountain.txt`
- Demo project: `https://github.com/Mingxi-Farron/niagara-llm-workflow-demo`
- Optional MCP plugin path: `https://github.com/Mingxi-Farron/unreal_mcp_niagara_toolset`
- Tested with: Unreal Engine 5.7.2 and 5.8 on Windows 11
- Expected compatibility: Unreal Engine 5.x, as long as Niagara's text export structure remains compatible

# Access to Read Niagara Logic
This workflow lets an LLM read the internal logic of a Niagara system by exporting the asset into a text-based format. Instead of only reading exposed parameters through the standard Unreal Editor API, this pipeline exports the Niagara asset data, filters out noisy data, and produces a smaller `.txt` file that the LLM can inspect.

## Quick Workflow
### Steps
1. Put the provided Python script `niagara_export.py` at this path inside your Unreal project path (create the `Python/` folder if it is missing):
`<ProjectDir>/Content/Python/niagara_export.py`
 
2. Open the Unreal project.

3. Run the export command from the Unreal Python console or Output Log, and change the path to your target Niagara asset path (`/Game/NS_Fountain`).

   <p align="center">
     <img src="assets/images/python_cmd_input.png" alt="cmd terminal location" width="680">
   </p>
   <p align="center"><em>cmd terminal location</em></p>

     ```python
     import niagara_export
     niagara_export.export("/Game/NS_Fountain")
     ```

4. The script will generate two files, and their paths will show up in the Output Log:
      - .t3d: the raw Unreal text export of the Niagara asset
      - .txt: a filtered, LLM-readable version containing the useful Niagara logic

5. Give the generated `.txt` file to the LLM and ask it to read the Niagara system logic from that file.


### Result
It produces an LLM-readable text representation of Niagara logic. 

### Why Put the Script in This Path

Unreal Engine automatically adds the project's `Content/Python` directory to its Python module search path. Because the script is placed at `<ProjectDir>/Content/Python/niagara_export.py`, it can be imported directly from the Unreal Python console using `import niagara_export`. The filename becomes the module name, so `niagara_export.py` is imported as `niagara_export`.

### How to Change Target Asset

In this line, `niagara_export.export("/Game/NS_Fountain")`, replace the asset path with the Niagara System asset you want to export. A simpler route is to give the asset name to an LLM and ask for the correct path to use here.

### How to Find the Output

After the export finishes, Unreal will print the generated file paths in the Output Log. Use the `.txt` file when asking an LLM to analyze the Niagara system, because it removes noisy Unreal export data and keeps the relevant Niagara logic.

## What the Script Does
It does three things:
- loads an existing `.uasset` package into memory as Unreal `UObject` instances. `obj = unreal.load_asset(asset_path)`
- calls `UExporter` to serialize the loaded `UObject` graph and export it to a `.t3d` text file. `unreal.Exporter.run_asset_export_task(task)`
- filters out user-defined irrelevant data from the `.t3d` file and exports the filtered `.txt` file. `_filter(src, dst)`

The final exported `.txt` file can be read by an LLM because the format is readable, the essential code logic is present, and the file size is manageable.

## Process Breakdown
### Loading and text export
In the first two steps, the Python script automates two native Editor functions exposed to Python through the Unreal Editor Scripting API. More details:
- These functions are Unreal Editor features, part of the tool environment used to build the game, not packaged runtime game logic.
- Unreal Editor features are implemented primarily in C++. 
- Unreal exposes some of those editor features through scripting APIs, and Python is an official language for calling them.
- The script is loading and reading a specific Niagara asset instance, not reading the Niagara API documentation or the Niagara
  engine source code.

### Filtering .t3d to .txt
In the third step, the script filters data from the `.t3d` file and produces a much smaller `.txt` file that is ready to be read by an LLM. This filtering step is project-specific, meaning we decide which exported blocks and property lines are useful, noisy, or irrelevant. In the case of Niagara, where I only want the particle system's logic, I have defined the following as irrelevant:
  - compiled bytecode
  - GUIDs and hashes
  - editor UI state
  - embedded texture/material blocks
  - very long serialized lines
I did not write the code to filter these manually. Instead, I talked with an LLM agent, and it wrote the filtering code based on my instructions. You can customize which data you want to keep or remove here.

### .t3d and .txt File Reference
The example `.t3d` and `.txt` size reference is here:
- [NS_Fountain.t3d](assets/exports/NS_Fountain.t3d): 363,587 bytes  |  363.6 KB
- [NS_Fountain.txt](assets/exports/NS_Fountain.txt): 41,200 bytes  |  41.2 KB
  - Removed:      88.7% by size
<details>
<summary>The source code paths for Unreal Asset and UExporter are here:</summary>

- `C:\Program Files\Epic Games\UE_5.7\Engine\Source\Runtime\Engine\Public\AssetExportTask.h`
- `C:\Program Files\Epic Games\UE_5.7\Engine\Source\Runtime\Engine\Classes\Exporters\Exporter.h`
- `C:\Program Files\Epic Games\UE_5.7\Engine\Source\Runtime\Engine\Private\UnrealExporter.cpp`
- `C:\Program Files\Epic Games\UE_5.7\Engine\Source\Editor\UnrealEd\Classes\Exporters\ObjectExporterT3D.h`
- `C:\Program Files\Epic Games\UE_5.7\Engine\Source\Editor\UnrealEd\Private\EditorExporters.cpp`
</details>

## Manual vs. Automated Use
The Python script can be used in two ways:
1. The user types the commands into the Python console or Output Log command line.
- `import niagara_export`
- `niagara_export.export("/Game/NS_Fountain")` 
> give screenshot here
- In this example,
    - `niagara_export` is the module name inside the Python file located inside `<ProjectDir>/Content/Python`, which is Unreal's default search path.
    - `NS_Fountain.uasset` is the target Niagara asset.
- This is a straightforward manual process where the user calls the function in an already-open editor process.

2. Terminal call. This can be automated and run by an LLM.
-   & "C:\Program Files\Epic Games\UE_5.7\Engine\Binaries\Win64\UnrealEditor-Cmd.exe" `
    "C:\Path\To\YourProject\YourProject.uproject" `
    -run=pythonscript `
    -script="import niagara_export; niagara_export.export('/Game/NS_Fountain')"
- This executes the commands in Unreal's commandlet mode, which sets up an Unreal project/editor environment and runs the Python code. It does not open the fully interactive Unreal Editor window that we normally use.
- This fits the LLM agent automation workflow, where an LLM can write the Python script and run it right away without human intervention.

## Optional MCP Integration
The Python export workflow can also be exposed through Unreal MCP as a registered tool. This is not required for the basic Niagara export workflow, but it provides a cleaner agent-facing interface once MCP is already installed.

Instead of asking an agent to run a Python console command or commandlet, the user can ask the agent to export a Niagara system in natural language, and the agent can call the registered MCP tool directly.

Because Unreal MCP setup has its own requirements, the full step-by-step setup is covered separately in `https://github.com/Mingxi-Farron/unreal_mcp_niagara_toolset`.

## Q&A
- Q: Can other scripting languages also call the Asset and Export features from the Unreal Editor Scripting API?
    - A: Yes. Python is the official one, but you can call these from other languages too.
- Q: Does it have to be the `.t3d` text file? Are there any other formats?
    - A: The `.t3d` format is the default raw text format from `UExporter` for general `UObject` data. There are asset-specific formats such as FBX, PNG, CSV, etc.
- Q: Can we target multiple assets and export multiple `.txt` files in a batch?
    - A: Yes, as long as the Python script properly recognizes your target assets and runs the export pipeline in a batch.
- Q: What if I have made changes to the original asset and want the LLM to read my latest update?
    - A: You have to re-run the Python script and let the LLM read the `.txt` file again so the LLM agent is aware of the update.

## Why Not Just Use the Standard Unreal Editor API?
If you ask an LLM to extract data from a Niagara asset without giving it a specific approach, it will probably use the Unreal Editor APIs by default. Unreal Editor APIs only expose integration-level data: user parameters, exposed parameter names, asset references, emitter handles, renderer settings, and other editor-facing properties. They do not expose the internal Niagara graph structure or execution logic, whereas the Python pipeline above preserves them.
However, this is mostly integration-level information. It tells the LLM how the Niagara system connects to Blueprint, C++, and other systems, but it does not reliably expose the full internal graph logic. The export pipeline is better for LLM analysis because it preserves deeper nested structure, including emitter logic, module stacks, scratch pad content, graph relationships, and implementation details.

## Limitations
Time and token burn quickly when the LLM needs to read updates frequently. If you make changes in the original asset and the LLM needs to read the update, the whole export pipeline has to run again to export the `.txt` file, and the LLM has to read the whole `.txt` file. Therefore, even if the changes are minor, the cost of a single read iteration remains the same. This can get annoying during rapid debug and trial-and-error sessions, when we have to wait a few minutes just for the LLM to read the updated code even though we changed only one or two lines of logic.

# Access to Write: HLSL Code + HLSL Node + Custom Scratch Pad Module
Use an HLSL node in Niagara. Ask an LLM to generate HLSL code.

In the Niagara editor, we can add a custom scratch pad module where we wire up the nodes. It has an HLSL node that runs a block of HLSL code if the proper input and output parameters are wired up.

After the LLM has read the Niagara code, it knows all the simulation stages, the order of the modules, and what each module does. Now we can ask the LLM to generate the HLSL code that implements the target feature.

We have to do manual setup work for the HLSL to compile and run correctly:
- create all the new user-exposed parameters
- copy and paste the HLSL code into the node
- properly name all the input and output pins
- accurately set up the map-set and map-get of the scratch pad
- place the scratch pad module in the correct simulation stage
- order the modules correctly. 

Manual work can introduce mistakes and be hard to debug. Use the read pipeline above to extract the asset data with the latest changes, and an LLM can review it much faster and more precisely. It notices typos much more efficiently than I do.

## Quick Demo
We are going to start with the fountain template and add a feature that applies a constant in-and-out pulse to particles from a position read from an actor.

Use the following prompt template for clear instructional output from an LLM.

Example prompt: "I have a Niagara system that uses the default fountain. I want the system to read an actor's position in the level and use that position to apply a constant pulse to the particles within a radius range. That pulse should switch between an attractive force and a repelling force. Give me the new user-exposed parameters needed, the HLSL code for the custom scratch pad, the input and output variables of the HLSL code, the map-get and map-set parameters for the scratch pad, the simulation stage where I should put the scratch pad module, and the order of the modules inside the simulation stage. Do not write comments in the HLSL code. Map-get pins should clearly label the namespace for each parameter. HLSL output pins will go directly into Map-set. No calculations or logic happens between the HLSL node and Map-set."

<details>

  <summary>Example LLM output: actor-position pulse force for Niagara fountain particles</summary>

  Assumption: this is the default fountain particle emitter, and the force should affect existing particles during update. Put the scratch pad in `Particle Update`, before `Solve Forces and Velocity`.

  ## Feature

  Read an actor's world position through a Niagara user parameter, then apply a repeating attraction/repulsion pulse to particles inside a radius.

  ## New User Parameters

  | Name | Type | Purpose |
  |---|---|---|
  | `User.PulseCenter` | `Vector3` | Actor world position |
  | `User.PulseRadius` | `Float` | Radius where particles are affected |
  | `User.PulseStrength` | `Float` | Strength of the pulse force |
  | `User.PulsePeriod` | `Float` | Seconds per attract/repel cycle |
  | `User.PulseAttractFraction` | `Float` | Portion of each cycle spent attracting |
  | `User.PulseFalloffPower` | `Float` | Shape of the radial falloff |
  | `User.PulsePhaseOffset` | `Float` | Time offset for the pulse cycle |
  | `User.PulseEnabled` | `Bool` | Turns the pulse on or off |

  Suggested defaults:

  ```text
  User.PulseRadius = 300.0
  User.PulseStrength = 2500.0
  User.PulsePeriod = 1.0
  User.PulseAttractFraction = 0.5
  User.PulseFalloffPower = 1.0
  User.PulsePhaseOffset = 0.0
  User.PulseEnabled = true
  ```

  Update `User.PulseCenter` from the actor's world position in Blueprint or C++.

  ## Scratch Pad Module

  Create a new scratch pad module:

  ```text
  SP_ActorPulseForce
  ```

  Use this simulation stage:

  ```text
  Particle Update
  ```

  If the fountain emitter is GPU Sim, this still belongs in the particle update force stack, before force solving.

  ## Module Order Inside Particle Update

  ```text
  1. Gravity Force
  2. Drag
  3. Vortex Force / Curl Noise Force / other existing force modules
  4. SP_ActorPulseForce
  5. Solve Forces and Velocity
  6. Update Age
  7. Scale Color / Sprite Size / other visual update modules
  ```

  The important part is:

  ```text
  SP_ActorPulseForce
  Solve Forces and Velocity
  ```

  The scratch pad must run before `Solve Forces and Velocity`, because the default fountain solver reads `Transient.PhysicsForce` into `SolveForcesAndVelocity.Force` before it updates velocity.

  ## Map Get

  Read these values:

  ```text
  Particles.Position
  Transient.PhysicsForce

  Engine.Time
  Engine.DeltaTime

  User.PulseCenter
  User.PulseRadius
  User.PulseStrength
  User.PulsePeriod
  User.PulseAttractFraction
  User.PulseFalloffPower
  User.PulsePhaseOffset
  User.PulseEnabled
  ```

  ## Custom HLSL Inputs

  ```text
  Position : float3
  PhysicsForce : float3

  Time : float
  DeltaTime : float

  PulseCenter : float3
  PulseRadius : float
  PulseStrength : float
  PulsePeriod : float
  PulseAttractFraction : float
  PulseFalloffPower : float
  PulsePhaseOffset : float
  PulseEnabled : bool
  ```

  `DeltaTime` is included only if you want to switch this to velocity integration later. The force version does not need it.

  ## Custom HLSL Outputs

  ```text
  OutPhysicsForce : float3
  PulseMask : float
  PulseDirectionSign : float
  ```

  ## Custom HLSL Code

  ```hlsl
  float3 toCenter = PulseCenter - Position;
  float distSq = dot(toCenter, toCenter);
  float radius = max(PulseRadius, 0.001);
  float radiusSq = radius * radius;

  float inside = distSq <= radiusSq ? 1.0 : 0.0;
  float dist = sqrt(max(distSq, 0.000001));
  float3 dirToCenter = toCenter / dist;

  float period = max(PulsePeriod, 0.001);
  float phase = frac((Time + PulsePhaseOffset) / period);
  float attractFraction = saturate(PulseAttractFraction);
  float directionSign = phase < attractFraction ? 1.0 : -1.0;

  float normalizedDistance = saturate(dist / radius);
  float falloff = pow(1.0 - normalizedDistance, max(PulseFalloffPower, 0.001));
  float enabled = PulseEnabled ? 1.0 : 0.0;

  PulseMask = inside * falloff * enabled;
  PulseDirectionSign = directionSign;

  float3 pulseForce = dirToCenter * PulseStrength * directionSign * PulseMask;
  OutPhysicsForce = PhysicsForce + pulseForce;
  ```

  Positive `PulseDirectionSign` attracts particles toward the actor. Negative values repel particles away from the actor.

  ## Map Set

  Directly connect HLSL outputs into Map Set:

  ```text
  Transient.PhysicsForce = OutPhysicsForce
  Particles.PulseMask = PulseMask
  Particles.PulseDirectionSign = PulseDirectionSign
  ```

  `Particles.PulseMask` and `Particles.PulseDirectionSign` are optional custom particle attributes. Add them only if you want debug visualization or renderer-driven color changes.
</details>

### Manual Work Steps
<p align="center">
  <img src="assets/images/gpu_sim.png" alt="Turn on GPU Sim" width="680">
</p>
<p align="center"><em>Turn on GPU Sim</em></p>

<p align="center">
  <img src="assets/images/user_parameters.png" alt="Add user parameters" width="680">
</p>
<p align="center"><em>Add user parameters</em></p>

<p align="center">
  <img src="assets/images/custom_scratch_pad.png" alt="Custom scratch pad" width="680">
</p>
<p align="center"><em>Custom scratch pad</em></p>

<p align="center">
  <img src="assets/images/hlsl_node.png" alt="HLSL node in scratch pad" width="680">
</p>
<p align="center"><em>HLSL node in scratch pad</em></p>

<p align="center">
  <img src="assets/images/hlsl_pin_ready_map_get_ready.png" alt="Set up HLSL input pins and map-get pins" width="680">
</p>
<p align="center"><em>Set up HLSL input pins and map-get pins</em></p>

<p align="center">
  <img src="assets/images/code_ready_output_pin_ready.png" alt="HLSL code in node and output pin" width="680">
</p>
<p align="center"><em>HLSL code in node and output pin</em></p>

<p align="center">
  <img src="assets/images/fill_map_get_in_scratch_pad.png" alt="Fill Map-Get in scratch pad" width="680">
</p>
<p align="center"><em>Fill map get in scratch pad</em></p>

<p align="center">
  <img src="assets/images/correct_order.png" alt="Modules ordered correctly" width="680">
</p>
<p align="center"><em>Modules ordered correctly</em></p>



### Tips and Tricks
- Some HLSL parameters are `float3`. Use `Vector` in Niagara for the same effect. `Position` in Niagara will be treated as `float3` in HLSL.
- When populating HLSL inputs and outputs, the pin treats names as case-insensitive, but the HLSL code requires the correct capitalization. If you type a name with the wrong capitalization and then try to fix it, Niagara will not update it. Remove the pin, add a new pin, and name it correctly to fix this issue.

  <p align="center">
    <img src="assets/images/pin_naming_wrong.png" alt="Pin naming wrong unfixable" width="680">
  </p>
  <p align="center"><em>Pin naming wrong unfixable</em></p>

  <p align="center">
    <img src="assets/images/pin_naming_remove.png" alt="Remove pin" width="680">
  </p>
  <p align="center"><em>Remove pin</em></p>

  <p align="center">
    <img src="assets/images/pin_naming_right.png" alt="New Pin with correct name" width="680">
  </p>
  <p align="center"><em>New Pin with correct name</em></p>

- Adding named pins in the HLSL node first, and then linking them into Map-set and Map-get pins, will save the effort of creating them again in the Map-set and Map-get panels.

  <p align="center">
    <img src="assets/images/hlsl_pin_to_map_get.png" alt="Input Pin to Map Get" width="680">
  </p>
  <p align="center"><em>Input Pin to Map Get</em></p>

- Unlike most parameters set by user parameters, some input parameters are provided by the Engine, such as `DeltaTime`. When sourcing it from Map-Get, make sure to use the provided `Engine.DeltaTime`.

  <p align="center">
    <img src="assets/images/delta_time.png" alt="Engine's Delta Time" width="680">
  </p>
  <p align="center"><em>Engine's Delta Time</em></p>

- Another common input parameter is `Execution Index`. This should be sourced directly from the execution index node.

  <p align="center">
    <img src="assets/images/exec_index.png" alt="Execution Index" width="680">
  </p>
  <p align="center"><em>Execution Index</em></p>

- When I was doing this demo, I noticed that nothing was working after I finished setting up the system, even after I had checked the code several times. Therefore, I asked Codex to use the Python script to read the Niagara asset. It noticed that `PhysicsForce` had the wrong namespace, `Particles`, instead of `Transient`. Codex traced the logic inside the `.txt` file and found that the `Solve Forces and Velocity` module only reads `Transient.PhysicsForce`, not `Particles.PhysicsForce`, to update velocity and position. After I changed the namespace of `PhysicsForce`, it worked.

  <p align="center">
    <img src="assets/images/transient_physicsForce.png" alt="Transient Physics Force" width="680">
  </p>
  <p align="center"><em>Transient Physics Force</em></p>


## Limitations, Tips, and Tricks
Once you get familiar with the workflow, you can prompt an LLM with the intended structure, such as breaking down a single HLSL scratch pad into multiple modular modules. More modules also mean more manual work.

Manual setup work takes time, especially with complex features. They usually require a large number of user parameters. Manually typing the names of all the parameters can easily introduce mistakes that cause HLSL not to compile. However, it does force you to go through all the parameters beforehand and get familiar early with the options to tweak later.

The implementation-to-feedback cycle is slow. Cases where the code does not align with the intended behavior can happen, and time can be wasted. Therefore, make sure the LLM fully understands the intended features and behaviors before it generates the code. The example feature above is already well-scoped, but it still needs to be fully discussed and understood in the conversation history with the LLM.

The LLM only provides the HLSL code and the required environment. The developer needs to know how to navigate the Niagara editor interface.

Using the Python read pipeline to debug is precise, but it burns time and tokens because the LLM must read through all the code again. I suggest keeping this as a last resort rather than the default debugging path.

### In More Complex Niagara Systems, What It Particularly Helps With
- understand dense simulation logic or grid-style algorithms
- understand what all the parameters do before making any changes
- debug parameters that are not routed correctly in the node graph, which is hard to catch from the visual editor alone
