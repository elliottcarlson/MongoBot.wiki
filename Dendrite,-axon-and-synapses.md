Axon

The @axon decorator specifies that a method is a command available to be utilized by the bot.

Dendrite

An @axon decorated method needs to be instantiated with information about the source of the request. This is done by mixing in the method with the Dendrite class, which surfaces all the necessary functionality to the method to be able to communicate outward.

Synapses are specially decorated methods that are called via an observer pattern. While the content that comes in is in the form of a Dendrite, it does *not* have the full functionality of a Dendrite wrapped method. While it provides external communication, it does *not* provide the Synapse'd method with access to configuration variables, or even other methods within the class.