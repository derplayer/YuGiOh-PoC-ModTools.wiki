
##### Deck Editor #####
//Most of the values do not represent actual pixel offsets
//so it could be that those are not the right values
//but it just works™



  joey_pc_final_edit.exe+6EAA4 - 81 C1 D3010000        - add ecx,000001D3 { 467 }
  joey_pc_final_edit.exe+6EAB9 - C7 44 24 24 58020000  - mov [esp+24],00000258 { 600 }
    -glitches when reducing size (somekind of drawing panel or somethin)

  joey_pc_final_edit.exe+6EA5F - 83 E0 64              - and eax,64 { 100 }
  joey_pc_final_edit.exe+6EA67 - 83 C0 9C              - add eax,-64 { 156 }
    -controls deck card movement kinda

  0x05F33A8 
    -0046D2EC - A3 A8335F00 - mov [005F33A8],eax
    -joey_pc_final_edit.exe+6D2C7 - 81 F9 80000000        - cmp ecx,00000080 { 128 }
      -Animation Offset of card list window horizontal
    -joey_pc_final_edit.exe+6D2CF - B9 80000000           - mov ecx,00000080 { 128 } 
      -Offset of card list window horizontal
      -The card list window offset will drag the close button and the card list with it 
    joey_pc_final_edit.exe+6DFD2 - 81 C1 A8020000        - add ecx,000002A8 { 680 }
      -Offset of the card list window without the cards moving and spoopy
    
  joey_pc_final_edit.exe+6D2AA - 3D 00010000           - cmp eax,00000100 { 256 }
    -Animation Offset of the filter button box from the card list vertical
  joey_pc_final_edit.exe+6D2B7 - C7 85 04010000 00010000 - mov [ebp+00000104],00000100 { 256 }
    -Offset of the filter button box from the card list vertical
  
  joey_pc_final_edit.exe+6D29F - 83 C2 19              - add edx,19 { 25 }
    -Animation Opening Speed of card list
  joey_pc_final_edit.exe+6D27C - 83 C1 E7              - add ecx,-19 { 231 }
    -Animation Closing Speed of card list
  
  joey_pc_final_edit.exe+6D2F7 - 3D 80000000           - cmp eax,00000080 { 128 }
    -Close Button of card list Animation Offset when opend horizontal
  joey_pc_final_edit.exe+6D2FE - B8 80000000           - mov eax,00000080 { 128 }
    -Close Button of card list Offset when opend horizontal
  joey_pc_final_edit.exe+6D330 - 83 C2 64              - add edx,64 { 100 }
    -Is also moving close button of card list but for both opend or closed horizontal
  
  joey_pc_final_edit.exe+6D355 - 81 F9 80000000        - cmp ecx,00000080 { 128 }
    -Is the offset of the filter buttons horizontal for animation
  joey_pc_final_edit.exe+6D35D - B9 80000000           - mov ecx,00000080 { 128 }
    -Is the offset of the filter buttons horizontal
  joey_pc_final_edit.exe+6E019 - 68 6C020000           - push 0000026C { 620 }
    -Is the offset of the filter buttons horizontal but again spoopy cause only moving image
  
  joey_pc_final_edit.exe+6DFEF - 83 C0 80              - add eax,-80 { 128 }
    -Is the offset of the filter buttons vertical
  joey_pc_final_edit.exe+6E015 - 83 E8 27              - sub eax,27 { 39 }
    -Is the offset of the filter buttons vertical only image
  
  joey_pc_final_edit.exe+6D3BE - 3D 80000000           - cmp eax,00000080 { 128 }
    -Is the special filter button with the icon horizontal offset for animation
  joey_pc_final_edit.exe+6D3C5 - B8 80000000           - mov eax,00000080 { 128 }
    -Is the special filter button with the icon horizontal offset
  joey_pc_final_edit.exe+6D3D9 - BA 42030000           - mov edx,00000342 { 834 }
    -is the special filter button icon horizontal offset
  
  joey_pc_final_edit.exe+6D4D1 - 3D 80000000           - cmp eax,00000080 { 128 }
    -Filter Text bubble animation speed
  joey_pc_final_edit.exe+6D4E2 - 3D 80000000           - cmp eax,00000080 { 128 }
    -weird shit no animation at lower value
  joey_pc_final_edit.exe+6D4E9 - B8 80000000           - mov eax,00000080 { 128 }
    -animation speed glitch