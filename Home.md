Welcome to the flowerhub-huawei-monitor wiki!

# Homeassistant tips & trix

## Use SOC to add battery in Energy dashboard
1. Add two helpers of type 'input_number'.
[number example](https://github.com/MichaelPihlblad/flowerhub-huawei-monitor/assets/61126625/59420b8e-ff08-4730-939a-844729275dd3)
    * one to store energy going in to the battery 
    * one to store energy going out of the battery 
2. Add two helpers of type template sensors that reflects the input_number entities.
[template sensor example](https://github.com/MichaelPihlblad/flowerhub-huawei-monitor/assets/61126625/e1407d15-7f14-4708-b841-dc6505eab58c)
    * One for input energy to the battery 
    * One for output energy from the battery
3. Create Automation to update the respective input_number entitiy when battery SOC changes
    ```yaml
    alias: Calculate HV batt energy
    description: ""
    trigger:
      - platform: state
        entity_id:
          - sensor.flowerhub_monitor_storage_state_of_capacity
    condition: []
    action:
      - choose:
          - conditions:
              - alias: SOC increased
                condition: template
                value_template: >-
                  {{(trigger.from_state.state | float) < (trigger.to_state.state |
                  float) }}
            sequence:
              - service: input_number.set_value
                metadata: {}
                data:
                  value: >
                    {% set delta_soc = (trigger.to_state.state | float) -
                    (trigger.from_state.state | float) %}  {% set delta_kwh =
                    delta_soc * (15 / 100) %}  {{
                    states('input_number.hvbatt_chargedenergy_calc') | float +
                    delta_kwh }}
                target:
                  entity_id: input_number.hvbatt_chargedenergy_calc
            alias: Charging
          - conditions:
              - condition: template
                value_template: >-
                  {{(trigger.from_state.state | float) > (trigger.to_state.state |
                  float) }}
                alias: SOC decreasing
            sequence:
              - service: input_number.set_value
                metadata: {}
                data:
                  value: >
                    {% set delta_soc = (trigger.from_state.state | float) -
                    (trigger.to_state.state | float) %}  {% set delta_kwh =
                    delta_soc * (15 / 100) %}  {{
                    states('input_number.hvbatt_dischargedenergy_calc') | float +
                    delta_kwh }}
                target:
                  entity_id: input_number.hvbatt_dischargedenergy_calc
            alias: Discharging
    mode: single
    ```

4. Add the template sensors to the Energy dashboard config as battery in/out energy

