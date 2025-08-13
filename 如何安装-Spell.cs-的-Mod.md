文件：Scripts\Spells\Base\Spell.cs

/*---------------------------------------------------- BaseStoreKey 转换 --------------------------------------------------

该块允许咒语系统检查并从施法者背包内的任何 BaseStoreKey 或 MasterKey 对象中提取试剂。

位置：此代码块位于 Scripts\Spells\Base 目录下的 Spell.cs 文件中。此代码块需要插入到 Spell 类的 ConsumeReagents 方法中，位于所有其他测试代码的下方，但在“return false”语句之前。在未修改的服务器上，此代码块应插入到 Spell.cs 文件的第 242 行。

安装：将此块放置到位，注意周围的结构。*/

[搜索]

	public virtual bool ConsumeReagents()
	{
		if (m_Scroll != null || !m_Caster.Player)
		{
			return true;
		}

		if (AosAttributes.GetValue(m_Caster, AosAttribute.LowerRegCost) > Utility.Random(100))
		{
			return true;
		}

		if (DuelContext.IsFreeConsume(m_Caster))
		{
			return true;
		}

		Container pack = m_Caster.Backpack;

		if (pack == null)
		{
			return false;
		}

		if (pack.ConsumeTotal(m_Info.Reagents, m_Info.Amounts) == -1)
		{
			return true;
		}

		return false;
	}
[替换为]

	public virtual bool ConsumeReagents()
	{
		if (m_Scroll != null || !m_Caster.Player)
		{
			return true;
		}

		if (AosAttributes.GetValue(m_Caster, AosAttribute.LowerRegCost) > Utility.Random(100))
		{
			return true;
		}

		if (DuelContext.IsFreeConsume(m_Caster))
		{
			return true;
		}

		Container pack = m_Caster.Backpack;

		if (pack == null)
		{
			return false;
		}

		if (pack.ConsumeTotal(m_Info.Reagents, m_Info.Amounts) == -1)
		{
			return true;
		}
        // UNIVERSAL STORAGE KEYS START
        //pass the task of finding/consuming reagents to a static method in BaseStoreKey.  This allows the system to scan
        //all keys in your backpack for any reagents, and pick what it needs from each one.  Also, it will doublecheck the
        //backpack in case not everythinhg was found in the keys, but the rest is lying loose in the backpack
        if (BaseStoreKey.Consume(pack, m_Info.Reagents, m_Info.Amounts))
        {
            return true;
        }
        // UNIVERSAL STORAGE KEYS END
        return false;
	}