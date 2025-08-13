文件：Scripts\Items\Weapons\Ranged\BaseRanged.cs

/*---------------------------------------------------- BaseStoreKey Ammo ----------------------------------- 此块允许远程武器系统检查并从弓箭手背包内的任何 BaseStoreKey 或 MasterKey 对象中提取弹药。

位置：此块位于 Scripts\Items\Weapons\Ranged 下的 BaseRanged.cs 中。此块需要插入到 OnFired() 事件回调方法中。

在未修改的服务器上，可以在 BaseRanged.cs 的第 102 行左右找到它

安装：将此块放置到位，注意周围的结构。*/

[搜索]

	public virtual bool OnFired(Mobile attacker, Mobile defender)
	{
		if (attacker.Player)
		{
			BaseQuiver quiver = attacker.FindItemOnLayer(Layer.Cloak) as BaseQuiver;
			Container pack = attacker.Backpack;

			if (quiver == null || Utility.Random(100) >= quiver.LowerAmmoCost)
			{
				// consume ammo
				if (quiver != null && quiver.ConsumeTotal(AmmoType, 1))
				{
					quiver.InvalidateWeight();
				}
				else if (pack == null || !pack.ConsumeTotal(AmmoType, 1))
				{
					return false;
				}
			}
			else if (quiver.FindItemByType(AmmoType) == null && (pack == null || pack.FindItemByType(AmmoType) == null))
			{
				// lower ammo cost should not work when we have no ammo at all
				return false;
			}
		}

		attacker.MovingEffect(defender, EffectID, 18, 1, false, false);

		return true;
	}
[替换为]

	public virtual bool OnFired(Mobile attacker, Mobile defender)
	{
		if (attacker.Player)
		{
			BaseQuiver quiver = attacker.FindItemOnLayer(Layer.Cloak) as BaseQuiver;
			Container pack = attacker.Backpack;

			if (quiver == null || Utility.Random(100) >= quiver.LowerAmmoCost)
			{
				// consume ammo
				if (quiver != null && quiver.ConsumeTotal(AmmoType, 1))
				{
					quiver.InvalidateWeight();
				}
				else if (pack == null || !pack.ConsumeTotal(AmmoType, 1)/* UNIVERSAL STORAGE KEY BEGIN */ && !BaseStoreKey.Consume(pack, AmmoType, 1)/* UNIVERSAL STORAGE KEY END */)
				{
					return false;
				}
			}
			else if (quiver.FindItemByType(AmmoType) == null && (pack == null || pack.FindItemByType(AmmoType) == null))
			{
				// lower ammo cost should not work when we have no ammo at all
				return false;
			}
		}

		attacker.MovingEffect(defender, EffectID, 18, 1, false, false);

		return true;
	}