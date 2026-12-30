# Passkey Circular-Lockout & Recovery Stress-Test Simulator

Open `index.html` in a browser. For static hosting, publish that same file as the site root. You can also save the file and open it directly with the network disconnected.

The default is a US eSIM scenario with one phone, an OS-native keychain, cloud end-to-end encryption, and no usable independent recovery route. The baseline shows T1, T2 and T4 exposures together. The disaster switches run selected incidents together. Red paths are blocked prerequisites. Green paths are available independent routes.

- Set the sliders to the devices and hardware keys you can actually use. The model assumes keys are enrolled on the root accounts that support them.
- Select Cross-Platform Vault after putting the everyday credentials in that vault. Use Recovery assumptions to simulate self-dependent vault sign-in, verified migration, cloud recovery, or an offline vault recovery kit.
- After Cloud Account Suspended, the cloud may be unavailable even if independent credentials keep root email, vault and banking reachable.
- The Survival Score is an exercise heuristic. It starts at 18 and adds points for reachable roles and redundancy, with deductions for triggered failure trees in a selected incident.
- **Print blank sheet** opens the browser's print dialog. Print first, then write storage locations by hand. **Export Local Audit JSON** downloads the switches, simulated paths, score and source failure trees via an in-memory Blob.

The initial page load on a static host is a normal document request. The monitor counts outbound requests and uploads initiated by the running tool. There are no credentials, accounts, cookies, persistent storage, telemetry, external assets or network APIs in the page.

Run `node tools_src/test_tool.mjs` from the episode directory. The tests compare the embedded trees and live preconditions against the locked fixture. The worksheet and the graph use readable UI wording for the modeled outcomes. Actual recovery options depend on the provider and on each service's enrollment.
