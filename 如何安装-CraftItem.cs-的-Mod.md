文件：Scripts\Engines\Craft\Core\CraftItem.cs

/*---------------------------------------------------- BaseStoreKey 制作 (1/3) --------------------------------------

该块允许工艺系统检查并从工匠背包内的任何 BaseStoreKey 或 MasterKey 对象中提取资源。

位置：此块位于 Scripts\Engines\Craft\Core 目录下的 CraftItem.cs 文件中。此块需要插入到主 ConsumeRes 方法中，位于“if ( ourPack.GetBestGroupAmount( types[i], true, new CheckItemGroup( CheckHueGrouping ) ) < amount[i] ) {" 的代码块内。在未修改的服务器中，该代码块位于第 749 行，因此插入操作应从第 751 行开始。

安装：将此块放置到位，注意周围的结构。

*/

[搜索]

		else
			// ConstumeType.None ( it's basically used to know if the crafter has enough resource before starting the process )
		{
			index = -1;

			if (IsQuantityType(types))
			{
				for (int i = 0; i < types.Length; i++)
				{
					if (GetQuantity(ourPack, types[i]) < amounts[i])
					{
						index = i;
						break;
					}
				}
			}
			else
			{
				for (int i = 0; i < types.Length; i++)
				{
					if (ourPack.GetBestGroupAmount(types[i], true, CheckHueGrouping) < amounts[i])
					{
						index = i;
						break;
					}
				}
			}
		}
[替换为]

        else
        // ConstumeType.None ( it's basically used to know if the crafter has enough resource before starting the process )
        {
            index = -1;

            if (IsQuantityType(types))
            {
                for (int i = 0; i < types.Length; i++)
                {
                    if (GetQuantity(ourPack, types[i]) < amounts[i])
                    {
                        // UNIVERSAL STORAGE KEYS BEGIN
                        if (BaseStoreKey.CraftWithdraw(ourPack, types[i], amounts[i]))
                        {
                            continue;
                        }
                        // UNIVERSAL STORAGE KEYS END
                        index = i;
                        break;
                    }
                }
            }
            else
            {
                for (int i = 0; i < types.Length; i++)
                {
                    if (ourPack.GetBestGroupAmount(types[i], true, CheckHueGrouping) < amounts[i])
                    {
                        // UNIVERSAL STORAGE KEYS START
                        //perform a scan and withdraw of the requested resource if it is found.  If not, then let the standard
                        //operation continue
                        if (BaseStoreKey.CraftWithdraw(ourPack, types[i], amounts[i]))
                        {
                            //this overrides the failure condition and lets the thread continue on with the next type in the
                            //types list
                            continue;
                        }
                        //otherwise, report not found and abort
                        // UNIVERSAL STORAGE KEYS END
                        index = i;
                        break;
                    }
                }
            }
        }
/*---------------------------------------------------- BaseStoreKey 制作 (2/3) --------------------------------------

为了正确处理召回符文的制作，需要添加此项。

位置：此块位于 Scripts\Engines\Craft\Core 目录下的 CraftItem.cs 文件中。此块需要插入到主 ConsumeRes 方法中，位于以“if ( m_NameNumber == 1041267 )”开头的块内。在未修改的服务器中，此块位于第 689 行。*/

[搜索]

			if ( consumeExtra == null )
			{
				message = 1044253; // You don't have the components needed to make that.
				return false;
			}
[替换为]

            // UNIVERSAL STORAGE KEYS BEGIN
            if (consumeExtra == null)
            {
                //if you can withdraw from keys
                if (BaseStoreKey.CraftWithdraw(ourPack, new Type[] { typeof(RecallRune) }, 1))
                {
                    //flag the reference to the newly withdrawn item
                    consumeExtra = BaseStoreKey.LastWithdrawn;
                }
                else
                {
                    message = 1044253; // You don't have the components needed to make that.
                    return false;
                }
            }
            // UNIVERSAL STORAGE KEYS END
/*---------------------------------------------------- BaseStoreKey Crafting (3/3) ----------------------------------- 需要此附加功能才能正确处理使用 IHasQuantity 物品（食物、水）的制作。

位置：此块位于 Scripts\Engines\Craft\Core 下的 CraftItem.cs 中。此块需要插入到主 ConsumeRes 方法中。*/

[搜索]

			if (IsQuantityType(types))
			{
				for (int i = 0; i < types.Length; i++)
				{
					if (GetQuantity(ourPack, types[i]) < amounts[i])
					{
						index = i;
						break;
					}
				}
			}
[替换为]

            if (IsQuantityType(types))
            {
                for (int i = 0; i < types.Length; i++)
                {
                    if (GetQuantity(ourPack, types[i]) < amounts[i])
                    {
                        // UNIVERSAL STORAGE KEYS BEGIN
                        if (BaseStoreKey.CraftWithdraw(ourPack, types[i], amounts[i]))
                        {
                            continue;
                        }
                        // UNIVERSAL STORAGE KEYS END
                        index = i;
                        break;
                    }
                }
            }