文件：Scripts\Engines\Plants\MainPlantGump.cs

/*---------------------------------------------------- BaseStoreKey 植物护理 (1/2) --------------------------------------

该模块允许植物护理系统检查并从用户背包内的任何 BaseStoreKey 或 MasterKey 对象中提取水。

位置：此代码块位于 Scripts\Engines\Plants 目录下的 MainPlantGump.cs 文件中。此代码块需要插入到 OnResponse() 方法中，即 case 6: switch 代码块的第一个部分。确保它位于 from.Target() 行之前。在未修改的服务器上，它位于 MainPlantGump.cs 文件的 285 行左右。

安装：将此块放置到位，注意周围的结构。

*/

[搜索]

                    if (!foundUsableWater)
                    {
                        from.Target = new PlantPourTarget(this.m_Plant);
                        from.SendLocalizedMessage(1060808, "#" + this.m_Plant.GetLocalizedPlantStatus().ToString()); // Target the container you wish to use to water the ~1_val~.
                    }
[替换为]

                    if (!foundUsableWater)
                    {
                        from.Target = new PlantPourTarget(this.m_Plant);
                        // UNIVERSAL STORAGE KEYS START
                        //perform the function to scan for keys, looking for a potion entry of the desired effect(s)
                        Item keyitem = BaseStoreKey.WithdrawByEntryType(from.Backpack, typeof(Solaris.ItemStore.BeverageEntry), 1, new object[] { BeverageType.Water });

                        //if something was found, return it
                        if (keyitem != null && keyitem is BaseBeverage)
                        {
                            from.Backpack.DropItem(keyitem);
                            m_Plant.Pour(from, keyitem);

                            //clean up the empty glassware that the keys spit out
                            keyitem.Delete();

                            //abort the cursor use
                            from.SendGump(new MainPlantGump(m_Plant));
                            return;
                        }
                        // UNIVERSAL STORAGE KEYS END
                        from.SendLocalizedMessage(1060808, "#" + this.m_Plant.GetLocalizedPlantStatus().ToString()); // Target the container you wish to use to water the ~1_val~.
                    }
/*---------------------------------------------------- BaseStoreKey 植物护理 (2/2) --------------------------------------

该块允许植物护理系统检查并从用户背包内的任何 BaseStoreKey 或 MasterKey 对象中提取药水。

位置：此代码块位于 Scripts\Engines\Plants 目录下的 MainPlantGump.cs 文件中。此代码块需要插入到 GetPotion() 方法中，位于整个 foreach(Item item in items) 语句之后。在未修改的服务器中，此代码块应插入到 384 行左右。

安装：将此块放置到位，注意周围的结构

*/

[搜索]

    public static Item GetPotion(Mobile from, PotionEffect[] effects)
    {
        if (from.Backpack == null)
            return null;

        Item[] items = from.Backpack.FindItemsByType(new Type[] { typeof(BasePotion), typeof(PotionKeg) });

        foreach (Item item in items)
        {
            if (item is BasePotion)
            {
                BasePotion potion = (BasePotion)item;

                if (Array.IndexOf(effects, potion.PotionEffect) >= 0)
                    return potion;
            }
            else
            {
                PotionKeg keg = (PotionKeg)item;

                if (keg.Held > 0 && Array.IndexOf(effects, keg.Type) >= 0)
                    return keg;
            }
        }

        return null;
    }
[替换为]

    public static Item GetPotion(Mobile from, PotionEffect[] effects)
    {
        if (from.Backpack == null)
            return null;

        Item[] items = from.Backpack.FindItemsByType(new Type[] { typeof(BasePotion), typeof(PotionKeg) });

        foreach (Item item in items)
        {
            // UNIVERSAL STORAGE KEYS START
            //perform the function to scan for keys, looking for a potion entry of the desired effect(s)
            Item keyitem = BaseStoreKey.WithdrawByEntryType(from.Backpack, typeof(Solaris.ItemStore.PotionEntry), 1, new object[] { effects });

            //if something was found, return it
            if (keyitem != null)
            {
                return keyitem;
            }
            //otherwise return nothing
            // UNIVERSAL STORAGE KEYS END
            if (item is BasePotion)
            {
                BasePotion potion = (BasePotion)item;

                if (Array.IndexOf(effects, potion.PotionEffect) >= 0)
                    return potion;
            }
            else
            {
                PotionKeg keg = (PotionKeg)item;

                if (keg.Held > 0 && Array.IndexOf(effects, keg.Type) >= 0)
                    return keg;
            }
        }

        return null;
    }