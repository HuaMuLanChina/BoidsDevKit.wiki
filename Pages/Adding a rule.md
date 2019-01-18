## _Steps_

1. Inherit from one of the basic rule class, like WeightedRule.

	public
    class Constant : WeightedRule
    {
	}
	
2. provide the essential enum for the new rule RuleTypesEM , ForceTypesEM
   RuleTypes.cs
   
	public enum RuleTypesEM
    {
        NONE,
        Constant,
		.....
	}
	
   ForceTypes.cs
   
	public
    enum ForceTypesEM
    {
        NONE,
        Constant,
		....
	}
3. provide a serialization class obj for the new rule.
   RuleSPs.cs
	
	\[System.Serializable\]
    public class ConstantParam : RuleParam
    {
		public Vector3 Force;
		
        private ConstantParam() : base(RuleTypesEM.Test, SubRuleTypeEM.WeightedRule)
        {
        }

        public static RuleParam Create()
        {
            return new ConstantParam();
        }
    }
	
   Feed the creation method for factory partern
   
	[System.Serializable]
    public class RuleParam : Foldout
    {
		....
		public static RuleParam CreateRuleParam(RuleTypesEM type)
        {
            switch (type)
            {
                case RuleTypesEM.Constant:
                    return ConstantParam.Create();
					.....
			}
		}
	}

   Provide serialization type for serialization
   
	[System.Serializable]
    public class FlockParam : Foldout
    {
        public FLockTypeEM Type;

        public bool IsDrawBoid, IsDrawBoidAcc, IsDrawSmoothBoid;
        public Vector3 GizmoSize;

        public GeneralParam GeneralParam;

        [
            XmlArrayItem(Type = typeof(ConstantParam)),// Type for xml serialization
			.....
        ]
        public RuleParamList Rules;
		.....
	}
	
4. Fill all abstract member

	public
    class Constant : WeightedRule
    {
        public override ForceTypesEM RuleForceType { get { return ForceTypesEM.Constant; } }

        private Vector3 mForce;
        public Vector3 Force { get { return mForce; } set { mForce = value; } }

        private Constant(ConstantParam TP):base(RuleTypesEM.Constant, TP)
        { }

        protected override Vector3 Accumulate(IBoidCellUnit boid)
        {
            return mForce;
        }

        public static IWeightedRule Create(ConstantParam RP)
        {
            return new Constant(RP);
        }
    }
	
   Feed factory creation partern
   RuleFactory.cs
   
	public
    class RuleFactory
    {
        public static IWeightedRule WeightedRuleCreate(RuleParam RP)
        {
            switch (RP.RuleType)
            {
                case RuleTypesEM.Constant:
                    return Constant.Create((ConstantParam)RP);
					......
			}
		}
	}

5. Provide UI for this rule

   BoidsManagerWindow.cs
   
	private void DrawConstant(Constant rule ,ConstantParam TP)
	{
		EditorGUI.BeginChangeCheck();
		rule.Force = EditorGUILayout.Vector3Field("Force", rule.Force);
		if (EditorGUI.EndChangeCheck())
		{
			Undo.RecordObject(mBoidsManager, "Change Params to Constant");
			TP.Force = rule.Force;
		}
	}
	
	private void DrawWeightedRule(IWeightedRule rule, RuleParam RP)
	{
		if (rule.RuleType != RP.RuleType || rule.SubRuleType != SubRuleTypeEM.WeightedRule)
		{
			throw new System.InvalidProgramException("UI displayed type don't sync with serialized object type.\nTry Load Asset again.");
		}
		switch (rule.RuleType)
		{
			case RuleTypesEM.Test:
				DrawTest((Test)rule, (ConstantParam)RP);
				break;
				......
		}
	}