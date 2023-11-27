Here, you can find all of the forwards and natives provided by the ***Fake Particle System***. To make use of these, your plugin must `#include <fakeparticles>`.

# Natives
### *TFTrophies_GetArgI*
Retrieves an int value from `data/tf2_trophies.cfg`, associated with the given trophy. **Returns the int value associated with the given trophy and arg, or defaultVal if no such value was found.**
<details>

<summary>View Parameters</summary>

- `trophy` - The name of the trophy to find the arg of, IE "My Cool Trophy".
- `arg` - The name of the arg, IE "my_cool_arg".
- `defaultVal` - The default value to be returned if no value is found.

</details>

### *TFTrophies_GetArgF*
Retrieves a float value from `data/tf2_trophies.cfg`, associated with the given trophy. **Returns the float value associated with the given trophy and arg, or defaultVal if no such value was found.**
<details>

<summary>View Parameters</summary>

- `trophy` - The name of the trophy to find the arg of, IE "My Cool Trophy".
- `arg` - The name of the arg, IE "my_cool_arg".
- `defaultVal` - The default value to be returned if no value is found.

</details>

### *TFTrophies_GetArgS*
Retrieves a string value from `data/tf2_trophies.cfg`, associated with the given trophy. **Returns the string value associated with the given trophy and arg, stored in the output buffer. Returns an empty string if no such value is found.**
<details>

<summary>View Parameters</summary>

- `trophy` - The name of the trophy to find the arg of, IE "My Cool Trophy".
- `arg` - The name of the arg, IE "my_cool_arg".
- `output` - Output buffer.

</details>

### *TFTrophies_GiveTrophies*
Immediately distributes trophies, regardless of whether the round has ended or not. Has no parameters.

# Forwards
### *TFTrophies_OnTrophyAwarded*
Called whenever the Trophy System tries to hand out an award. **Returns an Action. Return Plugin_Handled or Plugin_Stop to prevent the award from being processed, otherwise change "winner" to the client who should win this trophy and return any value other than Plugin_Handled.**
<details>

<summary>View Parameters</summary>

- `trophy` - The name of the Trophy being processed, IE "My Cool Trophy".
- `winner` - The client who should win the Trophy. If set to a valid client, that client will be given this Trophy.

</details>