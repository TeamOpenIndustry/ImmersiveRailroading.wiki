## Overview

The Steam Hammer is used to process some parts before they are placed onto a Frame. It is the smallest machine in Immersive Railroading, requiring a mere 5 blocks in width, 1 in depth, and 6 in height.
`<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8"/>
    <title>TEST PAGE</title>
    <meta property="og:title" content="Steam Hammer"/>
    <meta property="og:type" content="website"/>
    <style>
        .tooltip {
            position: relative;
            display: inline-block;3
        }

        .tooltip .data-minetip-text {
            visibility: hidden;
            position: fixed;
            background-color: #100010;
            background-color: rgba(16,0,16,0.94);
            color: #FFF;
            padding: 0.375em;
            font-family: Mojang,sans-serif;
            font-size: 14px;
            letter-spacing: -0.5px;
            word-spacing: 6px;
            line-height: 1.25em;
            text-shadow: 0.125em 0.125em 0 #3F3F3F;
            margin: 0.125em 0.25em;
            pointer-events: none;
            z-index: 2000
        }

        .tooltip .data-minetip-text:before {
            content: "";
            position: absolute;
            top: 0.125em;
            right: -0.125em;
            bottom: 0.125em;
            left: -0.125em;
            border: 0.125em solid #100010;
            border-style: none solid;
            border-color: rgba(16,0,16,0.94)
        }

        .tooltip .data-minetip-text:after {
            content: "";
            position: absolute;
            top: 0.125em;
            right: 0;
            bottom: 0.125em;
            left: 0;
            border: 0.125em solid #2D0A63;
            border-image: -webkit-linear-gradient(rgba(80,0,255,0.31),rgba(40,0,127,0.31)) 1;
            border-image: linear-gradient(rgba(80,0,255,0.31),rgba(40,0,127,0.31)) 1
        }

        .tooltip:hover .data-minetip-text {
            visibility: visible;
        }

        .CraftingGrid img {
            vertical-align: top
        }

        @font-face {
            font-family: "Mojang";
            src: local('Mojang-Regular'),url(https://ftb.gamepedia.com/media/hydra/fonts/Mojang-Regular.ttf),url(Mojang-Regular.ttf) format('truetype');
            font-weight: normal
        }

        @font-face {
            font-family: "Mojang";
            src: local('Mojang-Bold'),url(https://ftb.gamepedia.com/media/hydra/fonts/Mojang-Bold.ttf),url(Mojang-Bold.ttf) format('truetype');
            font-weight: bold
        }
    </style>
</head>
<body>
    <span>
        <div style="float:none; left:0; top:0; width:288px; height:507px; position:relative;" class="CraftingGrid">
            <!--Layer 1-->
            <div style="left:32px; top:0px; width:32px; height:32px; position:absolute;" class="craftingGridNoBg gridItemContainer CraftingGridCell tooltip">
                <a href="https://ftb.gamepedia.com/Heavy_Engineering_Block" title="Heavy Engineering Block">
                    <span title="Heavy Engineering Block">
                        <span class="tilesheet" style="background-image:url('Tilesheet_IE_32.png');background-position:-224px -32px;width:32px;height:32px;display:block">
                            <br/>
                        </span>
                    </span>
                </a>
                <span class="grid data-minetip-text">
                  Heavy Engineering Block
                </span>
            </div>
            <!--Layer 2-->
            <div style="left:32px; top:48px; width:32px; height:32px; position:absolute;" class="craftingGridNoBg gridItemContainer CraftingGridCell tooltip">
            <a href="https://ftb.gamepedia.com/Piston" title="Piston">
                <span title="https://ftb.gamepedia.com/Piston">
                    <span class="tilesheet" style="background-image:url('Tilesheet_V_32.png');background-position:-32px -704px;width:32px;height:32px;display:block">
                        <br/>
                    </span>
                </span>
            </a>
            <span class="grid data-minetip-text">
                Piston
            </span>
        </div>
        <!--Layer 3-->
        <div style="left:48px; top:88px; width:32px; height:32px; position:absolute;" class="craftingGridNoBg gridItemContainer CraftingGridCell tooltip">
            <a href="https://ftb.gamepedia.com/Light_Engineering_Block" title="Light Engineering Block">
                <span title="Light Engineering Block">
                    <span class="tilesheet" style="background-image:url('Tilesheet_IE_32.png');background-position:-192px -288px;width:32px;height:32px;display:block">
                        <br/>
                    </span>
                </span>
            </a>
            <span class="grid data-minetip-text">
                Light Engineering Block
            </span>
        </div>
        <div style="left:32px; top:96px; width:32px; height:32px; position:absolute;" class="craftingGridNoBg gridItemContainer CraftingGridCell tooltip">
            <a href="https://ftb.gamepedia.com/Heavy_Engineering_Block" title="Heavy Engineering Block">
                <span title="Heavy Engineering Block">
                    <span class="tilesheet" style="background-image:url('Tilesheet_IE_32.png');background-position:-224px -32px;width:32px;height:32px;display:block">
                        <br/>
                    </span>
                </span>
            </a>
            <span class="grid data-minetip-text">
              Heavy Engineering Block
            </span>
        </div>
        <div style="left:16px; top:104px; width:32px; height:32px; position:absolute;" class="craftingGridNoBg gridItemContainer CraftingGridCell tooltip">
            <a href="https://ftb.gamepedia.com/Light_Engineering_Block" title="Light Engineering Block">
                <span title="Light Engineering Block">
                    <span class="tilesheet" style="background-image:url('Tilesheet_IE_32.png');background-position:-192px -288px;width:32px;height:32px;display:block">
                        <br/>
                    </span>
                </span>
            </a>
            <span class="grid data-minetip-text">
                Light Engineering Block
            </span>
        </div>
        <!--Layer 4-->
        <div style="left:64px; top:128px; width:32px; height:32px; position:absolute;" class="craftingGridNoBg gridItemContainer CraftingGridCell tooltip">
            <a href="https://ftb.gamepedia.com/Light_Engineering_Block" title="Light Engineering Block">
                <span title="Light Engineering Block">
                    <span class="tilesheet" style="background-image:url('Tilesheet_IE_32.png');background-position:-192px -288px;width:32px;height:32px;display:block">
                        <br/>
                    </span>
                </span>
            </a>
            <span class="grid data-minetip-text">
                Light Engineering Block
            </span>
        </div>
        <div style="left:48px; top:136px; width:32px; height:32px; position:absolute;" class="craftingGridNoBg gridItemContainer CraftingGridCell tooltip">
            <a href="https://ftb.gamepedia.com/Light_Engineering_Block" title="Light Engineering Block">
                <span title="Light Engineering Block">
                    <span class="tilesheet" style="background-image:url('Tilesheet_IE_32.png');background-position:-192px -288px;width:32px;height:32px;display:block">
                        <br/>
                    </span>
                </span>
            </a>
            <span class="grid data-minetip-text">
                Light Engineering Block
            </span>
        </div>
        <div style="left:32px; top:144px; width:32px; height:32px; position:absolute;" class="craftingGridNoBg gridItemContainer CraftingGridCell tooltip">
            <a href="https://ftb.gamepedia.com/Heavy_Engineering_Block" title="Heavy Engineering Block">
                <span title="Heavy Engineering Block">
                    <span class="tilesheet" style="background-image:url('Tilesheet_IE_32.png');background-position:-224px -32px;width:32px;height:32px;display:block">
                        <br/>
                    </span>
                </span>
            </a>
            <span class="grid data-minetip-text">
              Heavy Engineering Block
            </span>
        </div>
        <div style="left:16px; top:152px; width:32px; height:32px; position:absolute;" class="craftingGridNoBg gridItemContainer CraftingGridCell tooltip">
            <a href="https://ftb.gamepedia.com/Light_Engineering_Block" title="Light Engineering Block">
                <span title="Light Engineering Block">
                    <span class="tilesheet" style="background-image:url('Tilesheet_IE_32.png');background-position:-192px -288px;width:32px;height:32px;display:block">
                        <br/>
                    </span>
                </span>
            </a>
            <span class="grid data-minetip-text">
                Light Engineering Block
            </span>
        </div>
        <div style="left:0px; top:160px; width:32px; height:32px; position:absolute;" class="craftingGridNoBg gridItemContainer CraftingGridCell tooltip">
            <a href="https://ftb.gamepedia.com/Light_Engineering_Block" title="Light Engineering Block">
                <span title="Light Engineering Block">
                    <span class="tilesheet" style="background-image:url('Tilesheet_IE_32.png');background-position:-192px -288px;width:32px;height:32px;display:block">
                        <br/>
                    </span>
                </span>
            </a>
            <span class="grid data-minetip-text">
                Light Engineering Block
            </span>
        </div>
        <!--Layer 5-->
        <div style="left:64px; top:176px; width:32px; height:32px; position:absolute;" class="craftingGridNoBg gridItemContainer CraftingGridCell tooltip">
            <a href="https://ftb.gamepedia.com/Light_Engineering_Block" title="Light Engineering Block">
                <span title="Light Engineering Block">
                    <span class="tilesheet" style="background-image:url('Tilesheet_IE_32.png');background-position:-192px -288px;width:32px;height:32px;display:block">
                        <br/>
                    </span>
                </span>
            </a>
            <span class="grid data-minetip-text">
                Light Engineering Block
            </span>
        </div>
        <div style="left:0px; top:208px; width:32px; height:32px; position:absolute;" class="craftingGridNoBg gridItemContainer CraftingGridCell tooltip">
            <a href="https://ftb.gamepedia.com/Light_Engineering_Block" title="Light Engineering Block">
                <span title="Light Engineering Block">
                    <span class="tilesheet" style="background-image:url('Tilesheet_IE_32.png');background-position:-192px -288px;width:32px;height:32px;display:block">
                        <br/>
                    </span>
                </span>
            </a>
            <span class="grid data-minetip-text">
                Light Engineering Block
            </span>
        </div>
        <!--Layer 6-->
        <div style="left:64px; top:224px; width:32px; height:32px; position:absolute;" class="craftingGridNoBg gridItemContainer CraftingGridCell tooltip">
            <a href="https://ftb.gamepedia.com/Light_Engineering_Block" title="Light Engineering Block">
                <span title="Light Engineering Block">
                    <span class="tilesheet" style="background-image:url('Tilesheet_IE_32.png');background-position:-192px -288px;width:32px;height:32px;display:block">
                        <br/>
                    </span>
                </span>
            </a>
            <span class="grid data-minetip-text">
                Light Engineering Block
            </span>
        </div>
        <div style="left:32px; top:240px; width:32px; height:32px; position:absolute;" class="craftingGridNoBg gridItemContainer CraftingGridCell tooltip">
            <a href="https://ftb.gamepedia.com/Block_of_Steel" title="Block of Steel">
                <span title="Block of Steel">
                    <span class="tilesheet" style="background-image:url('Tilesheet_IE_32.png');background-position:-32px -128px;width:32px;height:32px;display:block">
                        <br/>
                    </span>
                </span>
            </a>
            <span class="grid data-minetip-text">
              Block of Steel
            </span>
        </div>
        <div style="left:0px; top:256px; width:32px; height:32px; position:absolute;" class="craftingGridNoBg gridItemContainer CraftingGridCell tooltip">
            <a href="https://ftb.gamepedia.com/Light_Engineering_Block" title="Light Engineering Block">
                <span title="Light Engineering Block">
                    <span class="tilesheet" style="background-image:url('Tilesheet_IE_32.png');background-position:-192px -288px;width:32px;height:32px;display:block">
                        <br/>
                    </span>
                </span>
            </a>
            <span class="grid data-minetip-text">
                Light Engineering Block
            </span>
        </div>
<!--End of Model-->
</div>
</span>
</body>
</html>
`
It is built from:
*  3 x Heavy Engineering Block
*  1 x Block of Steel
*  1 x Piston
* 10 x Light Engineering Block

Operating the Steam Hammer requires power, which is input through the top block. To operate the hammer, right-click the central block to open the GUI. Place the item that should be processed in the left slot, and after a few moments it will move to the right slot, which means it is now ready for use.