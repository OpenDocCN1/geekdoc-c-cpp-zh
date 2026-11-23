# Claim 5.3.1. If \(\tau\) is along the True Path, and \(\tau\) is active at stage \(t\) and has a restraint at stage \(t\), then that restraint is not currently violated by some \(\rho\) directly below \(\tau\).

Proof. If \(\rho\) is below some finite outcome of \(\tau\), it creates blocks of size larger than that of restraint of \(\tau\). If \(\rho\) is below the infinite outcome of \(\tau\), it respects the restraint of \(\tau\) as discussed above.

# Claim 5.3.2. If \(\tau\) is along the True Path, and \(\tau\) is active at stage \(t\) and has a restraint at stage \(t\), then that restraint is not currently violated by some \(\rho\) off the True Path.

Proof. Note that the restraint is not violated at the stage it is originally imposed.

Assume \(\rho\) is not directly below \(\tau\), as that case is handled above.

If the True Path follows a finite outcome at the first place it and \(\rho\) differ, and \(\rho\) is to the left of the True Path, then any activity by \(\rho\) between the stage at which the restraint is imposed and the current stage has been rolled back.

If the True Path follows a finite outcome at the first place it and \(\rho\) differ, and \(\rho\) is to the right of the True path, then \(\rho\) cannot act between the stage at which the restraint is imposed and the current stage (as in order for it to act, \(\tau\) would have to be rolled back, removing the restraint).

If the True Path follows an infinite outcome at the first place it and \(\rho\) differ, then let \(\sigma\) be the meet of \(\tau\) and \(\rho\). Then \(\rho\) created blocks above the restraint of \(\sigma\), while \(\tau\) imposes its restraint beneath that of \(\sigma\).

# Claim 5.3.3. If \(\tau\) is along the True Path, and \(\tau\) imposes a restraint, there will come a stage \(t\) when either \(\tau\) will be rolled back to before it imposed this restraint, \(\tau\) will release this restraint and this release will never be rolled back, or the restraint will never be violated after stage \(t\).

Proof. Suppose that the restraint is neither rolled back nor resolved by \(\tau\). Then \(\tau\) will wait until the \(\sigma\) above it stop violating the restraint. The strategy \(\sigma\) can only violate the restraint of \(\tau\) if \(\tau\) extends the infinite outcome of \(\sigma\), and if \(\sigma\) has infinite final outcome, it can only be rolled back to any given step finitely many times. Thus, eventually, \(\sigma\) will never again violate the restraint of \(\tau\). Since no other strategies are capable of violating the restraint of \(\tau\), the restraint is never again violated.

# Claim 5.3.4. For any block created in \(\mathcal{L}\), the limit infimum of its size is finite.