* Build engine to simulate a combat patrol session
    * Rules
        * Action space
        * Win Condition / End State
    * Spatial Relationships
    * Terrain / Elevation
    * Objectives
    * Unit / Faction details
    * Faction model(s)
    * Use distributions to simulate dice rolls for performance benefits
* Model one of the existing combat patrols
* Logging and data persistence
* RL Architecture
    * Action space
    * Reward space
* Visualization of simulation
    * Faction ML model selection
    * Units, event actions (shooting, deaths, objectives), objectives, terrain, elevation
* Infrastructure
    * Microservice architecture
        * MVC
            * Image name template: ote:<major_ver>.<minor_ver>
        * Inference service and ml model
            * One for each model that we have trained
            * Image name template: ote-inference-\<faction>-\<quality>:<major_ver>.<minor_ver>.\<iteration>
