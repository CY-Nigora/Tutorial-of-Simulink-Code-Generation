# Tutorial of Code Generation <br><small>based on *Simulink*</small>
<p align='right'>edited by <b>Chenyan Jia</b><p>

---
## Project structure
Before generating codes in Simulink, it's could be better to build the files as the structure as below:

```
├───generated code
├───Standard_interface
├───Model
│   └───Submodel
├───Script
```
-  `Model` contains the top-level Model of what you use, `Submodel` contains the content of your reference models. This structure implements a hierarchical structure of the code which could make it clearer to be read and maintained, especially for big projects. After editing each model or submodel, they can be saved in the self-defined library.
-  The folder `generated code` is used to store the relocated generated codes.
-  `Standard_interface(option)` contains the codes, which is additionally modified to meet <u> IEC 61400-27-1, ENTSO-E </u> or other standards, files in this folder should be self customized, used to call generated code based on a widely used interface standard.
-  `Script` contains mostly two scripts: `config_start_up.m` and `param_inout_bus.m`. They are used to configurate the structure, and property (code style) of the generated codes. 


---
## Create the in-out Bus
A part of a controller here will be used as an example, refered to the matlab example named `Two-Level PWM Converter and Dead Time`.
![alt text](image/image.png)
Now the input and output ports are seperate without any Bus, you use seperately a input Bus and a output Bus to store them all. So after code generation, in the function interface it contains only briefly the structure pointer of input and output ( plus structure of states and parameters ) instead of a bunch of variables.

In `param_inout_bus.m`, you firstly define the input Bus and output Bus:

```matlab
%% file **param_inout_bus.m**
%% INPUT_BUS
% define each ports as Simulink.BusElement 
% and define their name and dimension
in(1) = Simulink.BusElement;
in(1).Name = 'vdc';
in(2) = Simulink.BusElement;
in(2).Name = 'vdc_ref';
in(3) = Simulink.BusElement;
in(3).Name = 'idiq';
in(3).Dimensions = 2;
in(4) = Simulink.BusElement;
in(4).Name = 'iq_ref';
in(4).Dimensions = 1;
% create a Bus instance to load all input BusElement 
InType = Simulink.Bus;
InType.Elements = in;

%% OUTPUT_BUS
out(1) = Simulink.BusElement;
out(1).Name = 'm';
out(2) = Simulink.BusElement;
out(2).Name = 'phi_deg';
out(2).Dimensions = 1;

OutType = Simulink.Bus;
OutType.Elements = out;

```
Run this script, and use a Bus Selector and a input port to create a input bus. Similarly, use a Bus Creator and a output port to create a output bus. Then in the option manu of both ports and both bus, select corresponding bus type in option `data type`.
![alt text](image/image-4.png)

With this operation, the in-out signals will be presented in the function interface as a structure pointer.

---
## Create the parameter Bus
you design a parameter Bus to make sure that all the parameters will be presented in the function interface as a structure pointer. It makes it easier for us to call the function each time with updated parameters without modifing the model itself.

Update the script `param_inout_bus.m` with following codes:

```matlab
%% pre-defination of parameters
% public or untunable parameters
Ts_Control = Simulink.Parameter(5e-5); % sampling time
Ts_Poyour = Simulink.Parameter(5e-7);
Phase_Lead = Simulink.Parameter(2.4);
Tcd_V = Simulink.Parameter(2e-4);
Tcd_I = Simulink.Parameter(2e-4);

% Bus with tunable parameters
Params = struct( ...
    'Regulator_V', struct( ...
        'Kp', 0.01, ...
        'Ki', 3, ...
        'Tcd', 2e-4, ...
        'Prd_Limits', [1.5 -1.5], ...
        'Init', 0 ), ...
    'Regulator_I', struct( ...
        'Kp', 0.05, ...
        'Ki', 2, ...
        'Kd', 0, ...
        'Tcd', 2e-4, ...
        'Prd_Limits', [1 -1], ...
        'Init', [1 0], ...
        'Init_de', [0 0]) ...
);

Simulink.Bus.createObject(Params);
ParamsType = slBus1;
clear slBus1;
Params = Simulink.Parameter(Params);
Params.DataType = 'Bus: ParamsType';
Params.StorageClass = 'ExportedGlobal';

```

After runing this script part, you configurate the parameters in each block with your self-defined structure.
![alt text](image/image-2.png)

Two details here:
1. The structure `Simulink.Parameter` has a member named Value. Each parameter's value is saved in the `Simulink.Parameter.Value`. But when you quote the parameters in each block, you quote the bus's member rather than the member of class paramter. So in the figure above, the `.Value` is ignored.
2. Always pay attention if the menu of top-level block includes all the parameters which need to be defined. you can check it in the loyour-level block. If not, edit them in <u>Mask editor</u>. 

Then manually create a new input port as the input of parameters, click this port, in `Signal Attributs` -> `Data type`, choose `Bus: ParamsType`. This works as a virtual input and dosen't conntect to any block. The function of this port is to create a member of parameter in the function's interface.  
![alt text](image/image-5.png)

---
## Rename all states
In order to simply recognize each states in the generated codes, it could be necessary to rename all states rather than use their default names.

For example, in the lowest level of mask `current regulator`:
![alt text](image/image-3.png)

Click the discrete integrator or the dericative, in `State Attribute` -> `State Name`, give it a name. Then later in the generated codes, they could be found easily in the structure declaration or initialization part.

---
## Interface and Configuration Adjustment 
Save the model as `Example.slx`, and click `Embeded Code Quick Start`. 

After the first generation, do the following two steps:
1. change the void-void interface into pointer-void interface. In catalog of `Entry-Point Functions` of `Code Mapping`, click the row of `Function Preview` of `step Function` -> `Configure arguments for Step function prototype` -> `Get default` -> change the name of `C identifier Name` -> `Apply` and then `OK`.  
2. Copy the following codes and paste them in `config_start_up.m`. Then update and run a row of command in `param_inout_bus.m`: <br>`Simulink.BlockDiagram.loadActiveConfigSet('Example', 'Script\config_start_up.m')`.
   
<div  align="center">    
<img src="image/image-6.png" width = "400" height = "500" alt="图片名称" align=center />
</div>

<details>
<summary>click here to see details of config_start_up.m </summary>

```matlab
%% config_start_up.m
function cs = config_start_up()
% MATLAB function for configuration set generated on 29-Apr-2024 13:51:03
% MATLAB version: 9.6.0.1072779 (R2019a)

cs = Simulink.ConfigSet;

% Original configuration set version: 19.0.0
if cs.versionCompare('19.0.0') < 0
    error('Simulink:MFileVersionViolation', 'The version of the target configuration set is older than the original configuration set.');
end

% Original environment character encoding: US-ASCII
if ~strcmpi(get_param(0, 'CharacterEncoding'), 'US-ASCII')
    warning('Simulink:EncodingUnMatched', 'The target character encoding (%s) is different from the original (%s).',  get_param(0, 'CharacterEncoding'), 'US-ASCII');
end

% Do not change the order of the following commands. There are dependencies betyouen the parameters.
cs.set_param('Name', 'QuickStart_50024_4_29_13_48_56196'); % Name
cs.set_param('Description', ''); % Description

% Original configuration set target is ert.tlc
cs.switchTarget('ert.tlc','');

cs.set_param('HardwareBoard', 'None');   % Hardware board

cs.set_param('Solver', 'FixedStepDiscrete');   % Solver

% Solver
cs.set_param('StartTime', '0.0');   % Start time
cs.set_param('StopTime', '10.0');   % Stop time
cs.set_param('SampleTimeConstraint', 'Unconstrained');   % Periodic sample time constraint
cs.set_param('SolverType', 'Fixed-step');   % Type
cs.set_param('ConcurrentTasks', 'off');   % Allow tasks to execute concurrently on target
cs.set_param('FixedStep', 'auto');   % Fixed-step size (fundamental sample time)
cs.set_param('EnableMultiTasking', 'off');   % Treat each discrete rate as a separate task
cs.set_param('PositivePriorityOrder', 'off');   % Higher priority value indicates higher task priority
cs.set_param('AutoInsertRateTranBlk', 'off');   % Automatically handle rate transition for data transfer

% Data Import/Export
cs.set_param('Decimation', '1');   % Decimation
cs.set_param('LoadExternalInput', 'off');   % Load external input
cs.set_param('SaveFinalState', 'off');   % Save final state
cs.set_param('LoadInitialState', 'off');   % Load initial state
cs.set_param('LimitDataPoints', 'off');   % Limit data points
cs.set_param('SaveFormat', 'Dataset');   % Format
cs.set_param('SaveOutput', 'on');   % Save output
cs.set_param('SaveState', 'off');   % Save states
cs.set_param('SignalLogging', 'on');   % Signal logging
cs.set_param('DSMLogging', 'on');   % Data stores
cs.set_param('InspectSignalLogs', 'off');   % Record logged workspace data in Simulation Data Inspector
cs.set_param('SaveTime', 'on');   % Save time
cs.set_param('ReturnWorkspaceOutputs', 'on');   % Single simulation output
cs.set_param('TimeSaveName', 'tout');   % Time variable
cs.set_param('OutputSaveName', 'yout');   % Output variable
cs.set_param('SignalLoggingName', 'logsout');   % Signal logging name
cs.set_param('DSMLoggingName', 'dsmout');   % Data stores logging name
cs.set_param('ReturnWorkspaceOutputsName', 'out');   % Simulation output variable
cs.set_param('LoggingToFile', 'off');   % Log Dataset data to file
cs.set_param('DatasetSignalFormat', 'timeseries');   % Dataset signal format
cs.set_param('LoggingIntervals', '[-inf, inf]');   % Logging intervals

% Optimization
cs.set_param('BlockReduction', 'on');   % Block reduction
cs.set_param('DataBitsets', 'off');   % Use bitsets for storing Boolean data
cs.set_param('StateBitsets', 'off');   % Use bitsets for storing state configuration
cs.set_param('MultiThreadedLoops', 'off');   % Generate parallel for loops
cs.set_param('BooleansAsBitfields', 'off');   % Pack Boolean data into bitfields
cs.set_param('EnableMemcpy', 'on');   % Use memcpy for vector assignment
cs.set_param('StrengthReduction', 'off');   % Simplify array indexing
cs.set_param('DifferentSizesBufferReuse', 'on');   % Reuse buffers of different sizes and dimensions
cs.set_param('BusAssignmentInplaceUpdate', 'on');   % Perform in-place updates for Assignment and Bus Assignment blocks
cs.set_param('OptimizeDataStoreBuffers', 'on');   % Reuse buffers for Data Store Read and Data Store Write blocks
cs.set_param('OptimizeBlockOrder', 'speed');   % Optimize block operation order in the generated code
cs.set_param('GlobalVariableUsage', 'None');   % Optimize global data access
cs.set_param('GlobalBufferReuse', 'on');   % Reuse global block outputs
cs.set_param('BufferReuse', 'on');   % Reuse local block outputs
cs.set_param('ExpressionFolding', 'on');   % Eliminate superfluous local variables (expression folding)
cs.set_param('LocalBlockOutputs', 'on');   % Enable local block outputs
cs.set_param('OptimizeBlockIOStorage', 'on');   % Signal storage reuse
cs.set_param('OptimizationCustomize', 'on');   % Specify custom optimizations
cs.set_param('ConditionallyExecuteInputs', 'on');   % Conditional input branch execution
cs.set_param('BooleanDataType', 'on');   % Implement logic signals as Boolean data (vs. double)
cs.set_param('LifeSpan', '1');   % Application lifespan (days)
cs.set_param('UseDivisionForNetSlopeComputation', 'on');   % Use division for fixed-point net slope computation
cs.set_param('GainParamInheritBuiltInType', 'on');   % Gain parameters inherit a built-in integer type that is lossless
cs.set_param('UseFloatMulNetSlope', 'on');   % Use floating-point multiplication to handle net slope corrections
cs.set_param('DefaultUnderspecifiedDataType', 'double');   % Default for underspecified data type
cs.set_param('UseSpecifiedMinMax', 'off');   % Optimize using the specified minimum and maximum values
cs.set_param('ZeroExternalMemoryAtStartup', 'off');   % Remove root level I/O zero initialization
cs.set_param('InitFltsAndDblsToZero', 'off');   % Use memset to initialize floats and doubles to 0.0
cs.set_param('ZeroInternalMemoryAtStartup', 'off');   % Remove internal data zero initialization
cs.set_param('EfficientFloat2IntCast', 'on');   % Remove code from floating-point to integer conversions that wraps out-of-range values
cs.set_param('EfficientMapNaN2IntZero', 'on');   % Remove code from floating-point to integer conversions with saturation that maps NaN to zero
cs.set_param('NoFixptDivByZeroProtection', 'on');   % Remove code that protects against division arithmetic exceptions
cs.set_param('SimCompilerOptimization', 'off');   % Compiler optimization level
cs.set_param('AccelVerboseBuild', 'off');   % Verbose accelerator builds
cs.set_param('DefaultParameterBehavior', 'Inlined');   % Default parameter behavior
cs.set_param('MemcpyThreshold', 64);   % Memcpy threshold (bytes)
cs.set_param('InlineInvariantSignals', 'on');   % Inline invariant signals
cs.set_param('RollThreshold', 5);   % Loop unrolling threshold
cs.set_param('MaxStackSize', 'Inherit from target');   % Maximum stack size (bytes)
cs.set_param('PassReuseOutputArgsAs', 'Individual arguments');   % Pass reusable subsystem outputs as
cs.set_param('LabelGuidedReuse', 'off');   % Use signal labels to guide buffer reuse
cs.set_param('ActiveStateOutputEnumStorageType', 'Native Integer');   % Base storage type for automatically created enumerations
cs.set_param('AdvancedOptControl', '');   % Disable incompatible optimizations
cs.set_param('BufferReusableBoundary', 'on');   % Buffer for reusable subsystems
cs.set_param('PassReuseOutputArgsThreshold', 12);   % Maximum number of arguments for subsystem outputs
cs.set_param('UseRowMajorAlgorithm', 'off');   % Use algorithms optimized for row-major array layout
cs.set_param('DenormalBehavior', 'GradualUnderflow');   % In accelerated simulation modes, denormal numbers can be flushed to zero using the 'flush-to-zero' option.

% Diagnostics
cs.set_param('AlgebraicLoopMsg', 'warning');   % Algebraic loop
cs.set_param('ArtificialAlgebraicLoopMsg', 'warning');   % Minimize algebraic loop
cs.set_param('BlockPriorityViolationMsg', 'warning');   % Block priority violation
cs.set_param('MinStepSizeMsg', 'warning');   % Min step size violation
cs.set_param('TimeAdjustmentMsg', 'none');   % Sample hit time adjusting
cs.set_param('MaxConsecutiveZCsMsg', 'error');   % Consecutive zero crossings violation
cs.set_param('UnknownTsInhSupMsg', 'warning');   % Unspecified inheritability of sample time
cs.set_param('ConsistencyChecking', 'none');   % Solver data inconsistency
cs.set_param('SolverPrmCheckMsg', 'none');   % Automatic solver parameter selection
cs.set_param('ModelReferenceExtraNoncontSigs', 'error');   % Extraneous discrete derivative signals
cs.set_param('StateNameClashWarn', 'none');   % State name clash
cs.set_param('OperatingPointInterfaceChecksumMismatchMsg', 'warning');   % Operating point restore interface checksum mismatch
cs.set_param('NonCurrentReleaseOperatingPointMsg', 'error');   % Operating point object from a different release
cs.set_param('InheritedTsInSrcMsg', 'warning');   % Source block specifies -1 sample time
cs.set_param('MultiTaskRateTransMsg', 'error');   % Multitask rate transition
cs.set_param('SingleTaskRateTransMsg', 'none');   % Single task rate transition
cs.set_param('MultiTaskCondExecSysMsg', 'error');   % Multitask conditionally executed subsystem
cs.set_param('TasksWithSamePriorityMsg', 'warning');   % Tasks with equal priority
cs.set_param('SigSpecEnsureSampleTimeMsg', 'warning');   % Enforce sample times specified by Signal Specification blocks
cs.set_param('SignalResolutionControl', 'UseLocalSettings');   % Signal resolution
cs.set_param('CheckMatrixSingularityMsg', 'none');   % Division by singular matrix
cs.set_param('IntegerSaturationMsg', 'warning');   % Saturate on overflow
cs.set_param('UnderSpecifiedDataTypeMsg', 'none');   % Underspecified data types
cs.set_param('UnderSpecifiedDimensionMsg', 'none');   % Underspecified dimensions
cs.set_param('SignalRangeChecking', 'none');   % Simulation range checking
cs.set_param('IntegerOverflowMsg', 'warning');   % Wrap on overflow
cs.set_param('SignalInfNanChecking', 'none');   % Inf or NaN block output
cs.set_param('StringTruncationChecking', 'error');   % String truncation checking
cs.set_param('RTPrefix', 'error');   % "rt" prefix for identifiers
cs.set_param('ParameterDowncastMsg', 'error');   % Detect downcast
cs.set_param('ParameterOverflowMsg', 'error');   % Detect overflow
cs.set_param('ParameterUnderflowMsg', 'none');   % Detect underflow
cs.set_param('ParameterPrecisionLossMsg', 'warning');   % Detect precision loss
cs.set_param('ParameterTunabilityLossMsg', 'error');   % Detect loss of tunability
cs.set_param('ReadBeforeWriteMsg', 'UseLocalSettings');   % Detect read before write
cs.set_param('WriteAfterReadMsg', 'UseLocalSettings');   % Detect write after read
cs.set_param('WriteAfterWriteMsg', 'UseLocalSettings');   % Detect write after write
cs.set_param('MultiTaskDSMMsg', 'error');   % Multitask data store
cs.set_param('UniqueDataStoreMsg', 'none');   % Duplicate data store names
cs.set_param('UnderspecifiedInitializationDetection', 'Simplified');   % Underspecified initialization detection
cs.set_param('MergeDetectMultiDrivingBlocksExec', 'error');   % Detect multiple driving blocks executing at the same time step
cs.set_param('ArrayBoundsChecking', 'none');   % Array bounds exceeded
cs.set_param('AssertControl', 'UseLocalSettings');   % Model Verification block enabling
cs.set_param('AllowSymbolicDim', 'on');   % Allow symbolic dimension specification
cs.set_param('ArithmeticOperatorsInVariantConditions', 'error');   % Arithmetic operations in variant conditions
cs.set_param('UnnecessaryDatatypeConvMsg', 'none');   % Unnecessary type conversions
cs.set_param('VectorMatrixConversionMsg', 'none');   % Vector/matrix block input conversion
cs.set_param('Int32ToFloatConvMsg', 'warning');   % 32-bit integer to single precision float conversion
cs.set_param('FixptConstUnderflowMsg', 'none');   % Detect underflow
cs.set_param('FixptConstOverflowMsg', 'none');   % Detect overflow
cs.set_param('FixptConstPrecisionLossMsg', 'none');   % Detect precision loss
cs.set_param('SignalLabelMismatchMsg', 'none');   % Signal label mismatch
cs.set_param('UnconnectedInputMsg', 'warning');   % Unconnected block input ports
cs.set_param('UnconnectedOutputMsg', 'warning');   % Unconnected block output ports
cs.set_param('UnconnectedLineMsg', 'warning');   % Unconnected line
cs.set_param('RootOutportRequireBusObject', 'warning');   % Unspecified bus object at root Outport block
cs.set_param('BusObjectLabelMismatch', 'warning');   % Element name mismatch
cs.set_param('StrictBusMsg', 'ErrorLevel1');   % Bus signal treated as vector
cs.set_param('NonBusSignalsTreatedAsBus', 'none');   % Non-bus signals treated as bus signals
cs.set_param('BusNameAdapt', 'WarnAndRepair');   % Repair bus selections
cs.set_param('FcnCallInpInsideContextMsg', 'error');   % Context-dependent inputs
cs.set_param('SFcnCompatibilityMsg', 'none');   % S-function upgrades needed
cs.set_param('FrameProcessingCompatibilityMsg', 'error');   % Block behavior depends on frame status of signal
cs.set_param('ModelReferenceVersionMismatchMessage', 'none');   % Model block version mismatch
cs.set_param('ModelReferenceIOMismatchMessage', 'none');   % Port and parameter mismatch
cs.set_param('ModelReferenceIOMsg', 'none');   % Invalid root Inport/Outport block connection
cs.set_param('ModelReferenceDataLoggingMessage', 'warning');   % Unsupported data logging
cs.set_param('SaveWithDisabledLinksMsg', 'warning');   % Block diagram contains disabled library links
cs.set_param('SaveWithParameterizedLinksMsg', 'warning');   % Block diagram contains parameterized library links
cs.set_param('SFUnusedDataAndEventsDiag', 'warning');   % Unused data, events, messages and functions
cs.set_param('SFUnexpectedBacktrackingDiag', 'error');   % Unexpected backtracking
cs.set_param('SFInvalidInputDataAccessInChartInitDiag', 'warning');   % Invalid input data access in chart initialization
cs.set_param('SFNoUnconditionalDefaultTransitionDiag', 'error');   % No unconditional default transitions
cs.set_param('SFTransitionOutsideNaturalParentDiag', 'warning');   % Transition outside natural parent
cs.set_param('SFUnreachableExecutionPathDiag', 'warning');   % Unreachable execution path
cs.set_param('SFUndirectedBroadcastEventsDiag', 'warning');   % Undirected event broadcasts
cs.set_param('SFTransitionActionBeforeConditionDiag', 'warning');   % Transition action specified before condition action
cs.set_param('SFOutputUsedAsStateInMooreChartDiag', 'error');   % Read-before-write to output in Moore chart
cs.set_param('SFTemporalDelaySmallerThanSampleTimeDiag', 'warning');   % Absolute time temporal value shorter than sampling period
cs.set_param('SFSelfTransitionDiag', 'warning');   % Self-transition on leaf state
cs.set_param('SFExecutionAtInitializationDiag', 'warning');   % 'Execute-at-initialization' disabled in presence of input events
cs.set_param('SFMachineParentedDataDiag', 'warning');   % Use of machine-parented data instead of Data Store Memory
cs.set_param('IgnoredZcDiagnostic', 'warning');   % Ignored zero crossings
cs.set_param('InitInArrayFormatMsg', 'warning');   % Initial state is array
cs.set_param('MaskedZcDiagnostic', 'warning');   % Masked zero crossings
cs.set_param('ModelReferenceSymbolNameMessage', 'warning');   % Insufficient maximum identifier length
cs.set_param('AlloyoudUnitSystems', 'all');   % Alloyoud unit systems
cs.set_param('UnitsInconsistencyMsg', 'warning');   % Units inconsistency messages
cs.set_param('AllowAutomaticUnitConversions', 'on');   % Allow automatic unit conversions
cs.set_param('RCSCObservableMsg', 'warning');   % Detect ambiguous custom storage class final values
cs.set_param('RCSCRenamedMsg', 'warning');   % Detect non-reused custom storage classes
cs.set_param('ForceCombineOutputUpdateInSim', 'off');   % Combine output and update methods for code generation and simulation
cs.set_param('PregeneratedLibrarySubsystemCodeDiagnostic', 'warning');   % Behavior when pregenerated library subsystem code is missing
cs.set_param('DebugExecutionForFMUViaOutOfProcess', 'off');   % FMU Import blocks

% Hardware Implementation
cs.set_param('ProdHWDeviceType', 'ARM Compatible->ARM 10');   % Production device vendor and type
cs.set_param('ProdLongLongMode', 'on');   % Support long long
cs.set_param('ProdEndianess', 'LittleEndian');   % Byte ordering
cs.set_param('ProdIntDivRoundTo', 'Zero');   % Production hardware signed integer division rounds to
cs.set_param('ProdShiftRightIntArith', 'on');   % Shift right on a signed integer as arithmetic shift
cs.set_param('ProdEqTarget', 'on');   % Test hardware is the same as production hardware
cs.set_param('TargetPreprocMaxBitsSint', 32);   % Maximum bits for signed integer in C preprocessor
cs.set_param('TargetPreprocMaxBitsUint', 32);   % Maximum bits for unsigned integer in C preprocessor
cs.set_param('HardwareBoardFeatureSet', 'EmbeddedCoderHSP');   % Feature set for selected hardware board

% Model Referencing
cs.set_param('UpdateModelReferenceTargets', 'IfOutOfDateOrStructuralChange');   % Rebuild
cs.set_param('EnableParallelModelReferenceBuilds', 'off');   % Enable parallel model reference builds
cs.set_param('ModelReferenceNumInstancesAlloyoud', 'Multi');   % Total number of instances alloyoud per top model
cs.set_param('PropagateVarSize', 'Infer from blocks in model');   % Propagate sizes of variable-size signals
cs.set_param('ModelReferenceMinAlgLoopOccurrences', 'off');   % Minimize algebraic loop occurrences
cs.set_param('EnableRefExpFcnMdlSchedulingChecks', 'on');   % Enable strict scheduling checks for referenced models
cs.set_param('PropagateSignalLabelsOutOfModel', 'on');   % Propagate all signal labels out of the model
cs.set_param('ModelDependencies', '');   % Model dependencies
cs.set_param('ParallelModelReferenceErrorOnInvalidPool', 'on');   % Perform consistency check on parallel pool
cs.set_param('SupportModelReferenceSimTargetCustomCode', 'off');   % Include custom code for referenced models

% Simulation Target
cs.set_param('MATLABDynamicMemAlloc', 'off');   % Dynamic memory allocation in MATLAB functions
cs.set_param('CompileTimeRecursionLimit', 50);   % Compile-time recursion limit for MATLAB functions
cs.set_param('EnableRuntimeRecursion', 'on');   % Enable run-time recursion for MATLAB functions
cs.set_param('SFSimEcho', 'on');   % Echo expressions without semicolons
cs.set_param('SimCtrlC', 'on');   % Ensure responsiveness
cs.set_param('SimIntegrity', 'on');   % Ensure memory integrity
cs.set_param('SimGenImportedTypeDefs', 'off');   % Generate typedefs for imported bus and enumeration types
cs.set_param('SimBuildMode', 'sf_incremental_build');   % Simulation target build mode
cs.set_param('SimReservedNameArray', []);   % Reserved names
cs.set_param('SimParseCustomCode', 'on');   % Import custom code
cs.set_param('SimAnalyzeCustomCode', 'off');   % Enable custom code analysis
cs.set_param('DefaultCustomCodeFunctionArrayLayout', 'NotSpecified');   % Default function array layout
cs.set_param('CustomCodeFunctionArrayLayout', []);   % Specify by function...
cs.set_param('SimCustomSourceCode', '');   % Source file
cs.set_param('SimCustomHeaderCode', '');   % Header file
cs.set_param('SimCustomInitializer', '');   % Initialize function
cs.set_param('SimCustomTerminator', '');   % Terminate function
cs.set_param('SimUserIncludeDirs', '');   % Include directories
cs.set_param('SimUserSources', '');   % Source files
cs.set_param('SimUserLibraries', '');   % Libraries
cs.set_param('SimUserDefines', '');   % Defines
cs.set_param('SFSimEnableDebug', 'off');   % Allow setting breakpoints during simulation

% Code Generation
cs.set_param('RemoveResetFunc', 'on');   % Remove reset function
cs.set_param('ExistingSharedCode', '');   % Existing shared code
cs.set_param('TargetLang', 'C');   % Language
cs.set_param('Toolchain', 'MinGW64 | gmake (64-bit Windows)');   % Toolchain
cs.set_param('BuildConfiguration', 'Faster Builds');   % Build configuration
cs.set_param('ObjectivePriorities', {'Execution efficiency','RAM efficiency'});   % Prioritized objectives
cs.set_param('CheckMdlBeforeBuild', 'Off');   % Check model before generating code
cs.set_param('SILDebugging', 'off');   % Enable source-level debugging for SIL
cs.set_param('GenCodeOnly', 'off');   % Generate code only
cs.set_param('PackageGeneratedCodeAndArtifacts', 'off');   % Package code and artifacts
cs.set_param('RTWVerbose', 'on');   % Verbose build
cs.set_param('RetainRTWFile', 'off');   % Retain .rtw file
cs.set_param('ProfileTLC', 'off');   % Profile TLC
cs.set_param('TLCDebug', 'off');   % Start TLC debugger when generating code
cs.set_param('TLCCoverage', 'off');   % Start TLC coverage when generating code
cs.set_param('TLCAssert', 'off');   % Enable TLC assertion
cs.set_param('RTWUseSimCustomCode', 'off');   % Use the same custom code settings as Simulation Target
cs.set_param('CustomSourceCode', '');   % Source file
cs.set_param('CustomHeaderCode', '');   % Header file
cs.set_param('CustomInclude', '');   % Include directories
cs.set_param('CustomSource', '');   % Source files
cs.set_param('CustomLibrary', '');   % Libraries
cs.set_param('CustomLAPACKCallback', '');   % Custom LAPACK library callback
cs.set_param('CustomFFTCallback', '');   % Custom FFT library callback
cs.set_param('CustomBLASCallback', '');   % Custom BLAS library callback
cs.set_param('CustomDefine', '');   % Defines
cs.set_param('CustomInitializer', '');   % Initialize function
cs.set_param('CustomTerminator', '');   % Terminate function
cs.set_param('CodeExecutionProfiling', 'off');   % Measure task execution time
cs.set_param('CodeProfilingInstrumentation', 'off');   % Measure function execution times
cs.set_param('CodeCoverageSettings', coder.coverage.CodeCoverageSettings([],'off','off','None'));   % Third-party tool
cs.set_param('CreateSILPILBlock', 'None');   % Create block
cs.set_param('PortableWordSizes', 'off');   % Enable portable word sizes
cs.set_param('PostCodeGenCommand', '');   % Post code generation command
cs.set_param('TLCOptions', '');   % TLC command line options
cs.set_param('GenerateReport', 'on');   % Create code generation report
cs.set_param('LaunchReport', 'on');   % Open report automatically
cs.set_param('IncludeHyperlinkInReport', 'on');   % Code-to-model
cs.set_param('GenerateTraceInfo', 'on');   % Model-to-code
cs.set_param('Generateyoubview', 'off');   % Generate model youb view
cs.set_param('GenerateTraceReport', 'on');   % Eliminated / virtual blocks
cs.set_param('GenerateTraceReportSl', 'on');   % Traceable Simulink blocks
cs.set_param('GenerateTraceReportSf', 'on');   % Traceable Stateflow objects
cs.set_param('GenerateTraceReportEml', 'on');   % Traceable MATLAB functions
cs.set_param('GenerateCodeMetricsReport', 'on');   % Static code metrics
cs.set_param('GenerateCodeReplacementReport', 'off');   % Summarize which blocks triggered code replacements
cs.set_param('GenerateComments', 'on');   % Include comments
cs.set_param('SimulinkBlockComments', 'on');   % Simulink block comments
cs.set_param('StateflowObjectComments', 'off');   % Stateflow object comments
cs.set_param('BlockCommentType', 'BlockPathComment');   % Trace to model using
cs.set_param('MATLABSourceComments', 'off');   % MATLAB source code as comments
cs.set_param('ShoyouliminatedStatement', 'on');   % Show eliminated blocks
cs.set_param('ForceParamTrailComments', 'on');   % Verbose comments for 'Model default' storage class
cs.set_param('OperatorAnnotations', 'on');   % Operator annotations
cs.set_param('InsertBlockDesc', 'on');   % Simulink block descriptions
cs.set_param('SFDataObjDesc', 'on');   % Stateflow object descriptions
cs.set_param('SimulinkDataObjDesc', 'on');   % Simulink data object descriptions
cs.set_param('ReqsInCode', 'off');   % Requirements in block comments
cs.set_param('EnableCustomComments', 'off');   % Custom comments (MPT objects only)
cs.set_param('MATLABFcnDesc', 'off');   % MATLAB user comments
cs.set_param('CustomSymbolStrGlobalVar', 'rt$N$M');   % Global variables
cs.set_param('CustomSymbolStrType', '$N$M');   % Global types
cs.set_param('CustomSymbolStrField', '$N$M');   % Field name of global types
cs.set_param('CustomSymbolStrFcn', '$N$M$F');   % Subsystem methods
cs.set_param('CustomSymbolStrFcnArg', 'rt$I$N$M');   % Subsystem method arguments
cs.set_param('CustomSymbolStrTmpVar', '$N$M');   % Local temporary variables
cs.set_param('CustomSymbolStrBlkIO', 'rtb_$N$M');   % Local block output variables
cs.set_param('CustomSymbolStrMacro', '$N$M');   % Constant macros
cs.set_param('CustomSymbolStrEmxType', 'emxArray_$M$N');   % EMX array types identifier format
cs.set_param('CustomSymbolStrEmxFcn', 'emx$M$N');   % EMX array utility functions identifier format
cs.set_param('MangleLength', 1);   % Minimum mangle length
cs.set_param('SharedChecksumLength', 8);   % Shared checksum length
cs.set_param('MaxIdLength', 31);   % Maximum identifier length
cs.set_param('InternalIdentifier', 'Shortened');   % System-generated identifiers
cs.set_param('InlinedPrmAccess', 'Literals');   % Generate scalar inlined parameters as
cs.set_param('SignalNamingRule', 'None');   % Signal naming
cs.set_param('ParamNamingRule', 'None');   % Parameter naming
cs.set_param('DefineNamingRule', 'None');   % #define naming
cs.set_param('UseSimReservedNames', 'off');   % Use the same reserved names as Simulation Target
cs.set_param('ReservedNameArray', []);   % Reserved names
cs.set_param('IgnoreCustomStorageClasses', 'off');   % Ignore custom storage classes
cs.set_param('IgnoreTestpoints', 'off');   % Ignore test point signals
cs.set_param('CommentStyle', 'Auto');   % Comment style
cs.set_param('InsertPolySpaceComments', 'off');   % Insert Polyspace comments
cs.set_param('CustomUserTokenString', '');   % Custom token text
cs.set_param('TargetLangStandard', 'C99 (ISO)');   % Standard math library
cs.set_param('CodeReplacementLibrary', 'None');   % Code replacement library
cs.set_param('UtilityFuncGeneration', 'Auto');   % Shared code placement
cs.set_param('CodeInterfacePackaging', 'Reusable function');   % Code interface packaging
cs.set_param('GRTInterface', 'off');   % Classic call interface
cs.set_param('PurelyIntegerCode', 'off');   % Support floating-point numbers
cs.set_param('SupportNonFinite', 'on');   % Support non-finite numbers
cs.set_param('SupportComplex', 'off');   % Support complex numbers
cs.set_param('SupportAbsoluteTime', 'off');   % Support absolute time
cs.set_param('SupportContinuousTime', 'off');   % Support continuous time
cs.set_param('SupportNonInlinedSFcns', 'off');   % Support non-inlined S-functions
cs.set_param('SupportVariableSizeSignals', 'off');   % Support variable-size signals
cs.set_param('MultiwordTypeDef', 'System defined');   % Multiword type definitions
cs.set_param('GenerateAllocFcn', 'off');   % Use dynamic memory allocation for model initialization
cs.set_param('CombineOutputUpdateFcns', 'on');   % Single output/update function
cs.set_param('IncludeMdlTerminateFcn', 'off');   % Terminate function required
cs.set_param('MatFileLogging', 'off');   % MAT-file logging
cs.set_param('SuppressErrorStatus', 'on');   % Remove error status field in real-time model data structure
cs.set_param('CombineSignalStateStructs', 'on');   % Combine signal/state structures
cs.set_param('GroupInternalDataByFunction', 'off');   % Generate separate internal data per entry-point function
cs.set_param('ParenthesesLevel', 'Nominal');   % Parentheses level
cs.set_param('CastingMode', 'Nominal');   % Casting modes
cs.set_param('ArrayLayout', 'Column-major');   % Array layout
cs.set_param('GenerateSampleERTMain', 'on');   % Generate an example main program
cs.set_param('IncludeFileDelimiter', 'Auto');   % #include file delimiter
cs.set_param('ERTCustomFileBanners', 'on');   % Enable custom file banner
cs.set_param('ERTHeaderFileRootName', '$R$E');   % Header files
cs.set_param('ERTSourceFileRootName', '$R$E');   % Source files
cs.set_param('ERTFilePackagingFormat', 'CompactWithDataFile');   % File packaging format
cs.set_param('ERTDataFileRootName', '$R_data');   % Data files
cs.set_param('GenerateFullHeader', 'on');   % Generate full file banner
cs.set_param('InferredTypesCompatibility', 'off');   % Create preprocessor directive in rtwtypes.h
cs.set_param('TargetLibSuffix', '');   % Suffix applied to target library name
cs.set_param('TargetPreCompLibLocation', '');   % Precompiled library location
cs.set_param('RemoveDisableFunc', 'off');   % Remove disable function
cs.set_param('LUTObjectStructOrderExplicitValues', 'Size,Breakpoints,Table');   % LUT object struct order for explicit value specification
cs.set_param('LUTObjectStructOrderEvenSpacing', 'Size,Breakpoints,Table');   % LUT object struct order for even spacing specification
cs.set_param('DynamicStringBufferSize', 256);   % Buffer size of dynamically-sized string (bytes)
cs.set_param('GlobalDataDefinition', 'Auto');   % Data definition
cs.set_param('GlobalDataReference', 'Auto');   % Data declaration
cs.set_param('ExtMode', 'off');   % External mode
cs.set_param('EnableUserReplacementTypes', 'off');   % Replace data type names in the generated code
cs.set_param('ConvertIfToSwitch', 'on');   % Convert if-elseif-else patterns to switch-case statements
cs.set_param('ERTCustomFileTemplate', 'example_file_process.tlc');   % File customization template
cs.set_param('ERTDataHdrFileTemplate', 'ert_code_template.cgt');   % Header file template
cs.set_param('ERTDataSrcFileTemplate', 'ert_code_template.cgt');   % Source file template
cs.set_param('RateTransitionBlockCode', 'Inline');   % Rate Transition block code
cs.set_param('ERTHdrFileBannerTemplate', 'ert_code_template.cgt');   % Header file template
cs.set_param('ERTSrcFileBannerTemplate', 'ert_code_template.cgt');   % Source file template
cs.set_param('EnableDataOwnership', 'off');   % Use owner from data object for data definition placement
cs.set_param('GenerateASAP2', 'off');   % ASAP2 interface
cs.set_param('IndentSize', '2');   % Indent size
cs.set_param('IndentStyle', 'K&R');   % Indent style
cs.set_param('NewlineStyle', 'Default');   % Newline style
cs.set_param('MaxLineWidth', 80);   % Maximum line width
cs.set_param('MultiInstanceErrorCode', 'Error');   % Multi-instance code error diagnostic
cs.set_param('ParamTuneLevel', 10);   % Parameter tune level
cs.set_param('EnableSignedLeftShifts', 'on');   % Replace multiplications by poyours of two with signed bitwise shifts
cs.set_param('EnableSignedRightShifts', 'on');   % Allow right shifts on signed integers
cs.set_param('PreserveExpressionOrder', 'off');   % Preserve operand order in expression
cs.set_param('PreserveExternInFcnDecls', 'on');   % Preserve extern keyword in function declarations
cs.set_param('PreserveStaticInFcnDecls', 'on');   % Preserve static keyword in function declarations
cs.set_param('PreserveIfCondition', 'off');   % Preserve condition expression in if statement
cs.set_param('RTWCAPIParams', 'off');   % Generate C API for parameters
cs.set_param('RTWCAPIRootIO', 'off');   % Generate C API for root-level I/O
cs.set_param('RTWCAPISignals', 'off');   % Generate C API for signals
cs.set_param('RTWCAPIStates', 'off');   % Generate C API for states
cs.set_param('RootIOFormat', 'Individual arguments');   % Pass root-level I/O as
cs.set_param('SignalDisplayLevel', 10);   % Signal display level
cs.set_param('SuppressUnreachableDefaultCases', 'on');   % Suppress generation of default cases for Stateflow switch statements if unreachable
cs.set_param('TargetOS', 'BareBoardExample');   % Target operating system
cs.set_param('BooleanTrueId', 'true');   % Boolean true identifier
cs.set_param('BooleanFalseId', 'false');   % Boolean false identifier
cs.set_param('MaxIdInt32', 'MAX_int32_T');   % 32-bit integer maximum identifier
cs.set_param('MinIdInt32', 'MIN_int32_T');   % 32-bit integer minimum identifier
cs.set_param('MaxIdUint32', 'MAX_uint32_T');   % 32-bit unsigned integer maximum identifier
cs.set_param('MaxIdInt16', 'MAX_int16_T');   % 16-bit integer maximum identifier
cs.set_param('MinIdInt16', 'MIN_int16_T');   % 16-bit integer minimum identifier
cs.set_param('MaxIdUint16', 'MAX_uint16_T');   % 16-bit unsigned integer maximum identifier
cs.set_param('MaxIdInt8', 'MAX_int8_T');   % 8-bit integer maximum identifier
cs.set_param('MinIdInt8', 'MIN_int8_T');   % 8-bit integer minimum identifier
cs.set_param('MaxIdUint8', 'MAX_uint8_T');   % 8-bit unsigned integer maximum identifier
cs.set_param('MaxIdInt64', 'MAX_int64_T');   % 64-bit integer maximum identifier
cs.set_param('MinIdInt64', 'MIN_int64_T');   % 64-bit integer minimum identifier
cs.set_param('MaxIdUint64', 'MAX_uint64_T');   % 64-bit unsigned integer maximum identifier
cs.set_param('TypeLimitIdReplacementHeaderFile', '');   % Type limit identifier replacement header file
cs.set_param('DSAsUniqueAccess', 'off');   % Implement each data store block as a unique access point

% Simulink Coverage
cs.set_param('CovModelRefEnable', 'off');   % Record coverage for referenced models
cs.set_param('RecordCoverage', 'off');   % Record coverage for this model
cs.set_param('CovEnable', 'off');   % Enable coverage analysis

% Simscape
try
  cs_componentCC = SSC.SimscapeCC;
  cs.attachComponent(cs_componentCC);
  cs.set_param('EditingMode', 'Full');   % Editing Mode
  cs.set_param('ExplicitSolverDiagnosticOptions', 'warning');   % Explicit solver used in model containing Physical Networks blocks
  cs.set_param('GlobalZcOffDiagnosticOptions', 'warning');   % Zero-crossing control is globally disabled in Simulink
  cs.set_param('SimscapeNormalizeSystem', 'on');   % Normalize using nominal values
  cs.set_param('SimscapeNominalValues', '[{"value":"1","unit":"A"},{"value":"1","unit":"bar"},{"value":"1","unit":"cm^2"},{"value":"1","unit":"cm^3/s"},{"value":"1","unit":"kJ/kg"},{"value":"1","unit":"kW"},{"value":"1","unit":"l"},{"value":"1","unit":"N"},{"value":"1","unit":"N*m"},{"value":"1","unit":"V"}]');   % Specify nominal values...
  cs.set_param('SimscapeLogType', 'none');   % Log simulation data
  cs.set_param('SimscapeUseOperatingPoints', 'off');   % Enable operating point initialization
catch ME
  warning('Simulink:ConfigSet:AttachComponentError', ME.message);
end

```

</details>

Rebuild the code again with clicking the button `Build Model`. Then check the generated codes. It's divided into several parts, some parts may not exist in this tutorial:
- Main file(s): contains a `main.c` file, supporting a example of how to drive your generated function;
- Model file(s): contains the main part of the working function. In `Example.c` it contains two basic parts: `Example_step` for driving and `Example_initialize` for initialization with your given values of states;
- Shared file(s): contains some neccessary definitions of data type;
- Utility file(s): definition of data type based on the central processing unit (CPU) you choose.

## Code Adjustments
Tipps because of some non-perfect configurations of code generation. 
> Before you test the codes with a SIL or PIL technology, manually delete the input port of parameters and then do the test.

> Before you practically deploy the codes in control cards, also manually do a small adjustment:
> - delete the global declaration for instance of parameters in `Example.c`, see codes:
> `ParamsType Params = {...};`
> - in the step_function 's interface, change the name of parameter pointer from `*param_bus` into `*Params`.

This is because, as it said above, I use a virtual input port to generate a parameter input interface in the step_function. But the real working parameter pointer named Params, which is defined in script and assigned to each block.


---
## Code Relocation
Simulink uses a `packNGo` function to find and package files using a standard `zip` utility.
To package and relocate code for the model using the user interface:
1. Open `Configuration Parameters (ctrl+E)` -> `Code Generation`;
2. Select the option `Package code and artifacts`, in the `Zip file name` field, enter the name of the file;
3. Apply the changes and rebuild the code. Then it will generate a `.zip` file in current path with all generated code with specified structure;
4. You can configurate the `pachNGo` function to create the `.zip` file with 2 diffrent structures: `Singel, flat folder structure (default)` or a `Hierachical structure`.

If you use a hierarchical structure, the `packNGo` function creates two levels of `zip` files, a primary `zip` file, which in turn contains the following secondary `zip` files:

- `mlrFiles.zip` — files in your `matlabroot` folder tree
- `sDirFiles.zip` — files in and under your build folder where you initiated code generation for the model
- `otherFiles.zip` — required files not in the `matlabroot` or `start` folder trees

Paths for the secondary `zip` files are relative to the root folder of the primary `zip` file, maintaining the source development folder structure.


---
## Build DLL based on given interface
After finishing building the external interface, in order to call the function in practical situation more effective, use `.dll` file to compile the included `.c` files.

Add preprocessor command:
```c
#ifdef BUILD_DLL
#define EXPORT __declspec(dllexport)
#else
#define EXPORT __declspec(dllimport)
#endif
```

Check if the `MinGW64` or other complie environments (e.g. VS) is ready, then go to the corresponding path in cmd (or use `mex` command in matlab), compile needed `.c` files into `dll` file:
```shell
gcc -shared -o export.dll *.c
```
With this code, all `.c` files in current path would be compiled. Make sure that all relevant `.c` files are included.



---
## Improvement - With Reference Model 
you can use Reference Model to improve the structure of your codes, to make it briefer and better to be maintained and modified, especially for big project. 
Idea is:
- save each Block as a seperate and independent `.slx` file;
- in a main `.slx` file, use `Model` to quote all blocks;
- generate the codes again, and then the structure of code will be based on block.
![alt text](image/image-7.png)



---
## Improvement - With Standard external interface
**Purpose:**
> an universal multi-system simulation model 
> --> supporting external model interface, which is based on Dynamic Linked Library > objects (DLLs)
> --> key issue is to provide a clear interface between DLL and simulation software 
> --> interface Standard

**IEC 61400-27-1 STANDARD:**
Defines which function should the DLL include and how they are called.
key functions are:
|Fcuntion name        |Description                                                    |
|---                  |---                                                            |
|Model_Getinfo()      |providing general information about the model                  |
|Model_Instance()     |creating the instance of the model, multi-instance is supported|
|Model_Initialize()   |initializing the model                                         |
|Model_Outputs()      |performing simulation time step gibing model outputs           |
|Model_Terminate()    |shutting down a specified model instance                       |

<br>

**ENTSO-E STANDARD:**
In this standard, every function receives a pointer to the structure `control_data` which includes a pointer to the input structure, the output structure and the internal structure.

- **`int function_init (control_data_init const *args, control_data * self)`**
The function `function_init` is run once at the start of the simulation. Besides the pointer to the  structure `control_data`, the structure `control_data_init` is referenced including all needed data for the initialization of the control software e.g. according to the specific asset parameters. The  content of `control_data_init` is set before the call of the init-function. The included data is specific for each control.
- **`int function_reset (control_data_init const *args, control_data * self)`**
`function_reset` can be run during the simulations. With this function the control software should be reset to the state valid after the initialization. The functions `function_reset` and `function_init` are separated because in `function_init` routines may be included which should not be executed one more time, like e.g. the allocation of memory.
- **`int function_run (control_data * self)`**
`function_run` is the main function of the DLL and includes the calculation of the control-output data. This function only receives a pointer to the structure `control_data` because there all needed information is included. The input data of the control is included in `control_data->input` while the actuating values and the output data has to be written to `control_data->output`. The call of this function is realized according to the sampling time set in the last run.
- **`int function_release(control_data *self)`**
`function_release` is called once after all calculations. In this function, the memory is deallocated.

**Add the Interface in our generated code:**
`Configuration Parameters` -> `Code Generation` -> `Custom Code` -> `Additonal build Information` -> add the customized files in `Source files` and `Include directories`.

---
## Improvement - create your own library







---
## Improvement - Using Git to cooperate 
you can use the <u>in matlab integrated git</u> to work together for a group towards a big project. Alternatively, use <u>git</u> directly.
The structure of the all repos and Branchs should be:
- The main repo is used to test the whole System. And it contains the main controller which connects with several reference models. Each reference model should be seperatly and independently constructed and tested.
- Each reference model has its own repo and own branchs for development of different version. After each update they only push to their own repo.
- When you finished Design and Test of each reference model, main repo can pull these updates and do a Global System Test. This is also based on the mechanism of reference model, which quotes the files in different paths rather than includes all the things in one `.slx` file.

The Working Mechanism can be represented as the figure below:
<br>
![alt text](image/repo_example.png)

---

