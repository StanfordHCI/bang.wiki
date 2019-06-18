This page describes the new Bang architecture, which is contained on the `newarch` branch. Please note that this architecture is very different from the Bang architecture contained on the `master` and other branches.

# Endpoint Overview
There are three important endpoints for accessing the Bang architecture. They are as follows:
1. Running Bang locally;
2. Accessing the production UI, on [https://bang-prod.deliveryweb.ru](https://bang-prod.deliveryweb.ru/batches)
3. Using `ssh` to get to the remote server.

# When do we use each of these endpoints?
Use **local bang** if you are:
* setting up for the first time and want to know what Bang looks and feels like (to learn how to set up, please follow the instructions on [this document](https://github.com/StanfordHCI/bang/wiki/%5BNewArch%5D-Building-and-Running-the-New-Architecture-Locally)!);
* testing a new feature that you are building for Bang;
* field testing a new experiment with "fake users."

Use **the production UI** if you are:
* launching Bang into the Amazon Mechanical Turk sandbox, where you can see what the experiment would look like in a live setting (however, _you_ are still the one testing the experiment);
* launching Bang live into Amazon Mechanical Turk for a real experiment with _real Turkers_.

Use **the remote server** if you are:
* trying to change the setting of the production UI from launching into the Sandbox to launching into live AMT, or vice versa. In other words, the server enables you to flip the switch that controls what the production UI does.
* trying to read Bang logs.