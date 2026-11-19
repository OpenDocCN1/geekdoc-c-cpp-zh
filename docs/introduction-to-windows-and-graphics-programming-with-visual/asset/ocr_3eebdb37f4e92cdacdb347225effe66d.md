supporting the beam is m_Rectangle2 which is defined and positioned by lines 15 and 16.

The function CreateContourPlotData called in line 14 of the OnNewDocument function will be described in conjunction with Table 9.23. It has the job of filling m_Array1 by performing stress calculations for the cantilever beam. These stress calculations use a few algebraic equations based on the theory of solid mechanics (typically part of a second year course for many engineering students).

The bending stress within the beam can be represented as:

Stress = Load * (BeamLength - x) * y / BeamMomInertia

where the Load is the force applied at the end of the beam and the BeamLength represents the total length of the beam. The distance to the stress calculation point as measured from the fixed end of the beam is given by x and the distance from the center of the beam to the stress calculation point is given by y. In this way, the bottom of the beam at the free end corresponds to x = BeamLength while y = -BeamHeight / 2 and the top of the beam at the fixed end is at x = 0 with y = +BeamHeight / 2.

The dimensions of the cross section of the beam determine the moment of inertia of the beam. This is an important beam characteristic and is calculated relatively simply for a rectangular beam cross section as

BeamMomInertia = (1/12) BeamWidth * (BeamHeight) 3

This expression appears directly in line 11 of the OnNewDocument function to calculate the member variable m_BeamMomInertia. As the function CreateContourPlotData begins execution, all of the beam dimensions and the moment of inertia have been defined. It then uses the stress equation above to calculate the stresses throughout the beam.

The function CreateContourPlotData is shown in Table 9.23. Line 04 of CreateContourPlotData contains the statements defining the number of x and y entries in the matrix and corresponds to the stress calculation