## _Steps_

1. Impliment IBoid Interface.

		public abstract class BoidNewType : Identified, IBoid
		{
			.....
		}
		
2. Add a new BOID_TYPE enum type.

   BoidCellUnit.cs
   
		public enum BOID_TYPE
		{
			NEWTYPE,
			.......
		}
		
3. Impliment IBoidCellUnit interface.

   BoidCellUnit.cs
		
		public class BoidCellUnitNewType : Boid, IBoidCellUnit
		{
			public override BOID_TYPE Type { get { return BOID_TYPE.NEWTYPE; } }
			......
		}
		
4. Add a Create Method for this new type.

   BoidCellUnit.cs
   
		public class BoidCellUnitNewType : Boid, IBoidCellUnit
		{
			public override BOID_TYPE Type { get { return BOID_TYPE.NEWTYPE; } }
			......
			public static IBoidCellUnit Create(IGridCell2D referredCell,int flockID)
			{
				return new BoidCellUnitNewType(referredCell, flockID);
			}
		}
		
   Use this Create method in BoidFactory.
   
   BoidFactory.cs
   
		public
		static class BoidFactory
		{
			public static IBoidCellUnit Create(
				BOID_TYPE type, 
				IGridCell2D referredCell,
				int FlockID
				)
			{
				switch(type)
				{
					case BOID_TYPE.NEWTYPE:
						return BoidCellUnitNewType.Create(referredCell, FlockID);
					........
					default:
						throw new System.InvalidOperationException("CELL_UNIT_TYPE not defined");
				}
			}
		}
	
5. Add serialize field in EmitterParam if this new type need something to serialize.

6. Provid UI interface in `DrawEmitter(Emitter Emitter, EmitterParam EP)`.
	
	BoidsEditWindow.cs