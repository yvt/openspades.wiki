During rendering a terrain, OpenSpades does a simple ambient occlusion in any configurations (and this cannot be disabled).

This is done by checking the existence of the neighbouring blocks, and multiplying the pre-computed AO texture to an _ambient_ light term.
