文件：Scripts\Spells\Sixth\Mark.cs

/*---------------------------------------------------- BaseStoreKey 标记 --------------------------------------

该块允许咒语系统检查并从施法者背包内的任何 BaseStoreKey 或 MasterKey 对象中提取召回符文。

位置：此代码块位于 Scripts\Spells\Sixth 目录下的 Mark.cs 文件中。此代码块需要插入到 MarkSpell 类的 OnCast 方法中，位于大括号 { 后的第一行。在未修改的服务器上，该代码块位于 Mark.cs 文件的第 28 行左右。

安装：将此块放置到位，注意周围的结构。*/

[搜索]

    public override void OnCast()
    {
        this.Caster.Target = new InternalTarget(this);
    }
[替换为]

    public override void OnCast()
    {
        // UNIVERSAL STORAGE KEYS START
        BaseStoreKey.FindItemByType(this.Caster.Backpack, typeof(RecallRune));
        // UNIVERSAL STORAGE KEYS END
        this.Caster.Target = new InternalTarget(this);
    }