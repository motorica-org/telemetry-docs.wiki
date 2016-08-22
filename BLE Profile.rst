Mechanical
==========

Theoretical profile
-------------------

::

	Handle  Description
	 0000   Service: Generic Access (1800)
	 0001   Characteristic: Device Name (2A00, read)
	 0002   Characteristic Value (string)
	 0003   Characteristic: Appearance (2A01, read)
	 0004   Characteristic Value (16bit enum)
	 0005   Service: Generic Attribute (1801)
	 0006   Service: Prosthetic Flex Status Service (e35c8bac-a062-4e3f-856d-2cfa87f2f171)
	 0007   Characteristic: Prosthetic Flex Status Characteristic (58d3c1f4-b253-4055-9d02-3932126539f8, read, notify)
	 0008   Characteristic Value (hex, 20 bytes) # TODO: we don't actually need 20b here
