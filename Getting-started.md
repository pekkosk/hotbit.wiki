* Hotbit comes comes with examples included. They can be accessed by [*Hotbit shell guide*](https://github.com/pekkosk/hotbit/wiki/Download-and-installation):
  ```python
  # list of examples that come along Hotbit
  hotbit -e
  # copy the example 'CH_parametrization' to present directory
  hotbit -e CH_parametrization
  ```

# The First Examples 

1. Ground-state calculation of Au dimer ([ground_state_calculation.py](https://github.com/pekkosk/hotbit/blob/master/hotbit/doc/examples/ground_state_calculation.py)):
  ```python
  # calculate Au dimer
  from ase import *
  from hotbit import Calculator

  calc=Calculator(SCC=True,width=0.05,txt='test.cal')
  Au2=Atoms('Au2',positions=[(0,0,0),(2.6,0,0)],cell=(10,10,10),pbc=False)
  Au2.center(vacuum=10)
  Au2.set_calculator(calc)
  print Au2.get_potential_energy()
  ```

2. Charge non-self-consistent and self-consistent calculations of CO dimer ([CO.py](https://github.com/pekkosk/hotbit/blob/master/hotbit/doc/examples/CO.py)):
  ```python
  # calculate CO dimer
  from ase import *
  from hotbit import Calculator

  for SCC in [False,True]:
      calc=Calculator(SCC=SCC,width=0.05,txt='test.cal')
      atoms=Atoms('Au2',positions=[(0,0,0),(1.13,0,0)],cell=(10,10,10),pbc=False)
      atoms.center(vacuum=10) #not necessary
      atoms.set_calculator(calc)
      print atoms.get_potential_energy()
  ```

3. Quench benzene molecule ([benzene.py](https://github.com/pekkosk/hotbit/blob/master/hotbit/doc/examples/benzene.py)):
  ```python
  from ase import *
  from hotbit import *
  from ase.data.molecules import molecule

  calc=Calculator(SCC=True, txt='benzene.cal')
  atoms=molecule('C6H6')
  atoms.set_pbc(False)
  atoms.center(vacuum=3)
  atoms.set_calculator(calc)

  traj=PickleTrajectory('quench.traj','w',atoms=atoms)
  qn=QuasiNewton(atoms)
  qn.attach(traj.write)
  qn.run()
  ```
4. Quench benzene molecule, using RPBC ([benzene_RPBC.py](https://github.com/pekkosk/hotbit/blob/master/examples/benzene_RPBC.py)):
  ```python
  from ase import *
  from hotbit import *
  from ase.data.molecules import molecule

  C6H6 = molecule('C6H6')
  calc = Hotbit(SCC=True,width=0.05,txt='benzene.cal')
  C6H6.set_calculator(calc)
  e6 = C6H6.get_potential_energy()

  atoms = Atoms(container='Wedge')
  atoms += C6H6[0]
  atoms += C6H6[6]
  atoms.set_container(angle=2*pi/6,height=5,pbcz=False)

  calc = Hotbit(SCC=True,width=0.05,txt='benzene_RPBC.cal',kpts=(6,1,1))
  atoms.set_calculator(calc)
  e1 = atoms.get_potential_energy()
  print e6/6,' should equal',e1

  traj=PickleTrajectory('quench.traj','w',atoms=atoms)
  qn=QuasiNewton(atoms)
  qn.attach(traj.write)
  qn.run()
  ```
