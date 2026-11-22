# Related Patterns

The INFORMATION PATTERN DISCOVERY PROCESS creates analytics models. The INFORMATION PATTERN DETECTING PROCESS runs either an analytics model or a decision model. The information decision definition process runs in an INFORMATION ANALYTICS NODE.

# Information Pattern Detecting Process

# Context

An organization requires an information process to support one of its activities.

# Problem

Where are the key predictive indicators occurring in the information collected by the organization? Predictive indicators are combinations of information values that suggest an event is likely to occur in the near future. The sooner they are detected and acted upon, the more effective the organization will be.

# Example

MCHS Trading is interested in understanding how the availability and timeliness of phone responses affects its Mail-Shop business and customer call center service.

# Forces

+   - Key predictive indicators are forever changing—They need to be constantly monitored and tuned to meet the current operational needs.

# Solution

Run either an analytics model or a decision model against the organization’s information to detect when patterns occur in the organization’s information that predicts a particular outcome. The information pattern detecting process (see Figure 7.18) takes the context passed to it from the information trigger and combines it with information in the information collection to invoke either an analytics model or a decision model. The results of the model and the information used to call it are stored in an information collection for later analysis. The results are passed back to trigger for action. The results of the action are saved at a later date with the results of the model when they are known.